<script lang="ts" setup>
import { ACESFilmicToneMapping, AmbientLight, AnimationMixer, CameraHelper, Clock, DirectionalLight, DirectionalLightHelper, EquirectangularReflectionMapping, FloatType, Fog, MathUtils, Mesh, MeshPhongMaterial, Object3D, PerspectiveCamera, PlaneGeometry, PMREMGenerator, Raycaster, Scene, Vector2, Vector3, WebGLRenderer } from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
import { onWatcherCleanup, ref, shallowRef, watch, watchEffect } from 'vue';
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
import { DRACOLoader, HDRCubeTextureLoader, RoomEnvironment } from 'three/examples/jsm/Addons.js';
import { Sky } from 'three/addons/objects/Sky.js';
import { useElementBounding, useEventListener, useRafFn } from '@vueuse/core';
import { RGBELoader } from "three/examples/jsm/loaders/RGBELoader.js";

const threeContainer = ref<HTMLCanvasElement | undefined>();
const renderer = shallowRef<WebGLRenderer | undefined>();
const controls = shallowRef<OrbitControls | undefined>();

const {height, width} = useElementBounding(threeContainer)

let mixer: AnimationMixer | undefined = undefined;
let model: Object3D | undefined = undefined;
let isModelScaled = false;
const clock = new Clock();

const scene = new Scene();
const camera = new PerspectiveCamera(
  75,
  width.value / window.innerHeight,
  0.1,
  1000,
);
camera.position.set( 0, 20, 100 );

const directionalLight = new DirectionalLight( 0xffffff, 0.5 );
directionalLight.position.set(0, 3, 5);
directionalLight.castShadow = true;
directionalLight.shadow.camera.top = 2;
directionalLight.shadow.camera.bottom = - 2;
directionalLight.shadow.camera.left = - 2;
directionalLight.shadow.camera.right = 2;
directionalLight.shadow.camera.near = 0.1;
directionalLight.shadow.camera.far = 40;
scene.add(directionalLight);

const plane = new Mesh( new PlaneGeometry( 10, 10 ), new MeshPhongMaterial( { color: 0xcbcbcb } ) );
plane.rotation.x = - Math.PI / 2;
plane.receiveShadow = true;
scene.add(plane);

const loader = new GLTFLoader();
loader.setDRACOLoader( new DRACOLoader().setDecoderPath( '/examples/jsm/libs/draco/' ));

const raycaster = new Raycaster();

watch(threeContainer, () => {
  onWatcherCleanup(() => {
    renderer.value?.dispose();
    controls.value?.dispose();

    model?.removeFromParent();
    model = undefined;
  })

  if (!threeContainer.value) return;

  renderer.value = new WebGLRenderer({canvas: threeContainer.value});
  renderer.value.setSize(window.innerWidth, window.innerHeight)
  renderer.value.shadowMap.enabled = true;

  controls.value = new OrbitControls(camera, threeContainer.value)
  controls.value.enableDamping = true;
  controls.value.dampingFactor = 0.05;

  loader.load('model.glb',
    ( gltf ) => {

      model = gltf.scene;
      scene.add( model );

      model.traverse( function ( object ) {

        if (object instanceof Mesh && object.isMesh ) object.castShadow = true;

      } );

      mixer = new AnimationMixer( model );

      const runAnimation = gltf.animations.find(anim => anim.name === "run")
      if (!runAnimation) return;

      const runAction = mixer.clipAction( runAnimation );
      runAction.play();
    },
  );
}, {immediate: true})

watchEffect(() => {
  if (!renderer.value) return

  renderer.value.toneMapping = ACESFilmicToneMapping;
  renderer.value.toneMappingExposure = 1;

  const pmremGenerator = new PMREMGenerator(renderer.value);
  pmremGenerator.compileEquirectangularShader();

  new RGBELoader()
  .load("skyes.hdr", (texture) => {
    texture.mapping = EquirectangularReflectionMapping;

    const envMap = pmremGenerator.fromEquirectangular(texture).texture;

    scene.background = envMap;
    scene.environment = envMap;

    texture.dispose();
    pmremGenerator.dispose();
  });
})

watch([width, height], () => {
  if (!renderer.value) return;

  camera.aspect = width.value / height.value;
  camera.updateProjectionMatrix();

  renderer.value.setSize(width.value, height.value, false);
}, { immediate: true })

useEventListener("pointerdown", (event: MouseEvent) => {
  if (!model) return;

  const pointer = new Vector2();
  pointer.x = (event.clientX / window.innerWidth) * 2 - 1;
  pointer.y = (-event.clientY / window.innerHeight) * 2 + 1;

  raycaster.setFromCamera(pointer, camera);

  if (raycaster.intersectObject(model, true).length > 0) {

    if (isModelScaled) {
      model.scale.divideScalar(2);
      isModelScaled = false;
    }
    else {
      model.scale.multiplyScalar(2);
      isModelScaled = true;
    }
  }
})

useRafFn(() => {
  if (controls.value) controls.value.update();

  if (mixer) mixer.update(clock.getDelta());

  if (renderer.value) renderer.value.render(scene, camera);
})
</script>

<template>
  <canvas id="scene" ref="threeContainer"></canvas>
</template>

<style scoped>

#scene {
  width: 100%;
  height: 100%;
}

</style>