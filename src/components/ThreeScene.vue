<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import * as THREE from 'three'
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'
import { CSS2DRenderer, CSS2DObject } from 'three/examples/jsm/renderers/CSS2DRenderer.js'
import modelUrl from '../assets/17358725799313a69c531-d63f-459c-b83e-4547c450b666.glb?url'

const container = ref<HTMLElement | null>(null)
const isMeasuring = ref(false)

let scene: THREE.Scene
let camera: THREE.PerspectiveCamera
let renderer: THREE.WebGLRenderer
let labelRenderer: CSS2DRenderer
let controls: OrbitControls
let animationId: number

let loadedModel: THREE.Group | null = null
const raycaster = new THREE.Raycaster()
const mouse = new THREE.Vector2()

let markerSize = 0.02
let measurementPoints: THREE.Vector3[] = []
let measurementObjects: THREE.Object3D[] = []
let activeLine: THREE.Line | null = null
let activeLabel: CSS2DObject | null = null

const initThree = () => {
  if (!container.value) return

  // Scene
  scene = new THREE.Scene()
  scene.background = new THREE.Color(0x242424)

  // Camera
  camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 10000)
  camera.position.set(0, 2, 5)

  // WebGL Renderer
  renderer = new THREE.WebGLRenderer({ antialias: true })
  renderer.setSize(window.innerWidth, window.innerHeight)
  renderer.setPixelRatio(window.devicePixelRatio)
  container.value.appendChild(renderer.domElement)

  // CSS2D Renderer for HTML Labels (Measurements)
  labelRenderer = new CSS2DRenderer()
  labelRenderer.setSize(window.innerWidth, window.innerHeight)
  labelRenderer.domElement.style.position = 'absolute'
  labelRenderer.domElement.style.top = '0px'
  container.value.appendChild(labelRenderer.domElement)

  // Controls - Bind to labelRenderer.domElement instead of renderer.domElement
  // because labelRenderer sits on top of the WebGL canvas
  controls = new OrbitControls(camera, labelRenderer.domElement)
  controls.enableDamping = true
  controls.dampingFactor = 0.05

  // We must re-enable pointer events on labelRenderer for OrbitControls to work
  labelRenderer.domElement.style.pointerEvents = 'auto'

  // Lights
  const ambientLight = new THREE.AmbientLight(0xffffff, 0.6)
  scene.add(ambientLight)

  const directionalLight = new THREE.DirectionalLight(0xffffff, 1)
  directionalLight.position.set(5, 10, 7.5)
  scene.add(directionalLight)

  // Load GLB Model
  const loader = new GLTFLoader()
  loader.load(
    modelUrl,
    (gltf) => {
      loadedModel = gltf.scene
      scene.add(loadedModel)

      // Center the model and adjust camera
      const box = new THREE.Box3().setFromObject(loadedModel)
      const center = box.getCenter(new THREE.Vector3())
      const size = box.getSize(new THREE.Vector3())

      // Move model so its center is at the origin
      loadedModel.position.sub(center)

      // Fit camera based on the model size
      const maxDim = Math.max(size.x, size.y, size.z)

      // Calculate dynamic marker size based on model scale
      markerSize = maxDim * 0.005

      const fov = camera.fov * (Math.PI / 180)
      let cameraZ = Math.abs(maxDim / 2 / Math.tan(fov / 2))
      cameraZ *= 1.5 // Breathing room

      camera.position.set(0, maxDim / 2, cameraZ)
      camera.lookAt(0, 0, 0)

      controls.target.set(0, 0, 0)
      controls.update()
    },
    undefined,
    (error) => console.error('Error loading model:', error)
  )

  // Event Listeners
  window.addEventListener('resize', onWindowResize)
  window.addEventListener('keydown', onKeyDown)

  // Attach pointer events to the labelRenderer canvas since it's on top
  labelRenderer.domElement.addEventListener('pointermove', onPointerMove)
  labelRenderer.domElement.addEventListener('pointerdown', onPointerDown)
}

const toggleMeasurement = () => {
  isMeasuring.value = !isMeasuring.value

  if (controls) {
    // Disable orbit controls when measuring to prevent camera movement while picking points
    controls.enabled = !isMeasuring.value
  }

  // If user cancels mid-measurement (only 1 point placed)
  if (!isMeasuring.value && measurementPoints.length === 1) {
    if (activeLine) {
      scene.remove(activeLine)
      measurementObjects = measurementObjects.filter((obj) => obj !== activeLine)
    }
    if (activeLabel) {
      scene.remove(activeLabel)
      measurementObjects = measurementObjects.filter((obj) => obj !== activeLabel)
    }
    const firstMarker = measurementObjects[measurementObjects.length - 1]
    if (firstMarker) {
      scene.remove(firstMarker)
      measurementObjects.pop()
    }

    measurementPoints = []
    activeLine = null
    activeLabel = null
  }
}

const clearMeasurements = () => {
  measurementObjects.forEach((obj) => scene.remove(obj))
  measurementObjects = []
  measurementPoints = []
  activeLine = null
  activeLabel = null
}

const onKeyDown = (e: KeyboardEvent) => {
  if (e.key === 'Escape' && isMeasuring.value) {
    toggleMeasurement()
  }
}

const onPointerMove = (event: PointerEvent) => {
  if (!isMeasuring.value || measurementPoints.length !== 1 || !activeLine || !activeLabel) return

  mouse.x = (event.clientX / window.innerWidth) * 2 - 1
  mouse.y = -(event.clientY / window.innerHeight) * 2 + 1

  raycaster.setFromCamera(mouse, camera)

  if (loadedModel) {
    const intersects = raycaster.intersectObject(loadedModel, true)

    if (intersects.length > 0) {
      const endPoint = intersects[0].point

      // Update dynamic line
      const positions = activeLine.geometry.attributes.position.array as Float32Array
      positions[3] = endPoint.x
      positions[4] = endPoint.y
      positions[5] = endPoint.z
      activeLine.geometry.attributes.position.needsUpdate = true

      // Update dynamic label text and position (midpoint)
      const distance = measurementPoints[0].distanceTo(endPoint)
      // Multiply by 100 assuming the 3D model units are meters (convert to cm)
      activeLabel.element.textContent = `${(distance * 100).toFixed(1)} cm`
      activeLabel.position.copy(measurementPoints[0]).lerp(endPoint, 0.5)
    }
  }
}

const onPointerDown = (event: PointerEvent) => {
  if (!isMeasuring.value || event.button !== 0) return // Only handle left clicks

  mouse.x = (event.clientX / window.innerWidth) * 2 - 1
  mouse.y = -(event.clientY / window.innerHeight) * 2 + 1

  raycaster.setFromCamera(mouse, camera)

  if (loadedModel) {
    const intersects = raycaster.intersectObject(loadedModel, true)

    if (intersects.length > 0) {
      const point = intersects[0].point

      // Create visual marker for the clicked point
      const markerGeo = new THREE.SphereGeometry(markerSize, 16, 16)
      const markerMat = new THREE.MeshBasicMaterial({ color: 0xff3333, depthTest: false })
      const marker = new THREE.Mesh(markerGeo, markerMat)
      marker.position.copy(point)
      marker.renderOrder = 1
      scene.add(marker)
      measurementObjects.push(marker)

      measurementPoints.push(point)

      if (measurementPoints.length === 1) {
        // First point clicked: Initialize the line and label
        const material = new THREE.LineBasicMaterial({ color: 0xff3333, depthTest: false })
        const geometry = new THREE.BufferGeometry().setFromPoints([point, point.clone()])
        activeLine = new THREE.Line(geometry, material)
        activeLine.renderOrder = 1
        scene.add(activeLine)
        measurementObjects.push(activeLine)

        const labelDiv = document.createElement('div')
        labelDiv.className = 'measurement-label'
        labelDiv.textContent = '0.0 cm'
        activeLabel = new CSS2DObject(labelDiv)
        activeLabel.position.copy(point)
        scene.add(activeLabel)
        measurementObjects.push(activeLabel)
      } else if (measurementPoints.length === 2) {
        // Second point clicked: Finalize the measurement
        measurementPoints = [] // Reset to allow next measurement
        activeLine = null
        activeLabel = null
      }
    }
  }
}

const animate = () => {
  animationId = requestAnimationFrame(animate)

  if (controls) {
    controls.update()
  }

  if (renderer && scene && camera) {
    renderer.render(scene, camera)
  }

  if (labelRenderer && scene && camera) {
    labelRenderer.render(scene, camera)
  }
}

const onWindowResize = () => {
  if (!camera || !renderer || !labelRenderer) return
  camera.aspect = window.innerWidth / window.innerHeight
  camera.updateProjectionMatrix()
  renderer.setSize(window.innerWidth, window.innerHeight)
  labelRenderer.setSize(window.innerWidth, window.innerHeight)
}

onMounted(() => {
  initThree()
  animate()
})

onUnmounted(() => {
  window.removeEventListener('resize', onWindowResize)
  window.removeEventListener('keydown', onKeyDown)

  if (animationId) cancelAnimationFrame(animationId)
  if (controls) controls.dispose()

  if (renderer && container.value) {
    container.value.removeChild(renderer.domElement)
    renderer.dispose()
  }

  if (labelRenderer && container.value) {
    labelRenderer.domElement.removeEventListener('pointermove', onPointerMove)
    labelRenderer.domElement.removeEventListener('pointerdown', onPointerDown)
    container.value.removeChild(labelRenderer.domElement)
  }
})
</script>

<template>
  <div class="app-wrapper">
    <div class="ui-panel">
      <button @click="toggleMeasurement" :class="{ active: isMeasuring }">
        {{ isMeasuring ? '退出测量 (ESC)' : '📏 开始测量' }}
      </button>
      <button @click="clearMeasurements" v-if="measurementObjects.length > 0">🗑️ 清除所有</button>
      <div class="help-text" v-if="isMeasuring">点击衣服表面任意两点测量距离</div>
    </div>

    <div ref="container" class="three-container"></div>
  </div>
</template>

<style scoped>
.app-wrapper {
  position: relative;
  width: 100vw;
  height: 100vh;
  overflow: hidden;
}

.ui-panel {
  position: absolute;
  top: 20px;
  left: 20px;
  z-index: 10;
  display: flex;
  align-items: center;
  gap: 12px;
}

button {
  padding: 10px 16px;
  background: rgba(40, 40, 40, 0.8);
  color: white;
  border: 1px solid #555;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
  font-weight: 500;
  backdrop-filter: blur(4px);
  transition: all 0.2s;
}

button:hover {
  background: rgba(60, 60, 60, 0.9);
  border-color: #777;
}

button.active {
  background: #aa3bff;
  border-color: #9a2bef;
  box-shadow: 0 0 10px rgba(170, 59, 255, 0.3);
}

.help-text {
  color: #ddd;
  font-size: 14px;
  background: rgba(0, 0, 0, 0.6);
  padding: 8px 12px;
  border-radius: 4px;
}

.three-container {
  width: 100%;
  height: 100%;
  position: absolute;
  top: 0;
  left: 0;
}

/* Using :deep() because CSS2DObject dynamically inserts elements into the DOM */
:deep(.measurement-label) {
  background: rgba(0, 0, 0, 0.75);
  color: #fff;
  padding: 4px 8px;
  border-radius: 4px;
  font-size: 13px;
  font-family: monospace;
  pointer-events: none; /* Crucial: lets clicks pass through to the 3D model */
  white-space: nowrap;
  margin-top: -15px; /* Offset to stay slightly above the line */
  border: 1px solid rgba(255, 255, 255, 0.2);
  user-select: none;
}
</style>
