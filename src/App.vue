<script setup>
import { onMounted, onUnmounted, ref } from "vue";
import * as Cesium from "cesium";
import deviceImage from "./images/签到二维码.png";

const devices = [
  { id: "device-003", name: "天河摄像头", longitude: 113.36, latitude: 23.13, status: "在线" },
  { id: "device-004", name: "海珠摄像头", longitude: 113.3, latitude: 23.1, status: "离线" },
];

const selectedDevice = ref(null);
const deviceEntities = [];
const devicesVisible = ref(true);

const toggleDevices = () => {
  devicesVisible.value = !devicesVisible.value;
  deviceEntities.forEach((entity) => { entity.show = devicesVisible.value; });
};

const flyToGuangzhou = () => {
  viewer.camera.flyTo({
    destination: Cesium.Cartesian3.fromDegrees(113.26, 23.13, 100000),
    duration: 2,
  });
};

let viewer;
let handler;
onMounted(() => {
  viewer = new Cesium.Viewer("cesiumContainer", {
    baseLayerPicker: false,
    baseLayer: new Cesium.ImageryLayer(new Cesium.OpenStreetMapImageryProvider({ url: "https://tile.openstreetmap.org/" })),
    terrainProvider: new Cesium.EllipsoidTerrainProvider(),
  });

  handler = new Cesium.ScreenSpaceEventHandler(viewer.scene.canvas);
  handler.setInputAction((movement) => {
    const pickedObject = viewer.scene.pick(movement.position);
    selectedDevice.value = Cesium.defined(pickedObject) && pickedObject.id ? pickedObject.id : null;
  }, Cesium.ScreenSpaceEventType.LEFT_CLICK);

  viewer.camera.setView({
    destination: Cesium.Cartesian3.fromDegrees(113.26, 23.13, 100000),
    orientation: {
      heading: Cesium.Math.toRadians(0),
      pitch: Cesium.Math.toRadians(-90),
      roll: Cesium.Math.toRadians(0),
    },
  });

  viewer.entities.add({
    id: "device-001", name: "广州", position: Cesium.Cartesian3.fromDegrees(113.26, 23.13, 0),
    point: { pixelSize: 14, color: Cesium.Color.RED, outlineColor: Cesium.Color.WHITE, outlineWidth: 2 },
    label: { text: "广州", font: "16px sans-serif", fillColor: Cesium.Color.RED, pixelOffset: new Cesium.Cartesian2(0, -20) },
  });
  viewer.entities.add({
    id: "device-002", name: "广州附近", position: Cesium.Cartesian3.fromDegrees(113.2644, 23.1291, 0),
    billboard: { image: deviceImage, width: 32, height: 32 },
  });

  devices.forEach((device) => {
    const entity = viewer.entities.add({
      id: device.id, name: device.name,
      position: Cesium.Cartesian3.fromDegrees(device.longitude, device.latitude, 0),
      point: {
        pixelSize: 14,
        color: device.status === "在线" ? Cesium.Color.GREEN : Cesium.Color.RED,
        outlineColor: Cesium.Color.WHITE,
        outlineWidth: 2,
      },
      properties: { status: device.status },
    });
    deviceEntities.push(entity);
  });

  viewer.entities.add({
    id: "polyline-001", name: "广州路线",
    polyline: {
      positions: Cesium.Cartesian3.fromDegreesArray([113.2644, 23.1291, 113.3245, 23.1065, 113.3612, 23.1247]),
      width: 5, material: Cesium.Color.BLUE,
    },
  });

  viewer.entities.add({
    id: "polygon-001", name: "广州部分区域",
    polygon: {
      hierarchy: Cesium.Cartesian3.fromDegreesArray([113.25, 23.14, 113.3, 23.14, 113.28, 23.1]),
      material: Cesium.Color.YELLOW.withAlpha(0.35), outline: true, outlineColor: Cesium.Color.YELLOW,
    },
  });
});

onUnmounted(() => {
  if (handler && !handler.isDestroyed()) handler.destroy();
  if (viewer && !viewer.isDestroyed()) viewer.destroy();
});
</script>

<template>
  <div id="cesiumContainer"></div>
  <div v-if="selectedDevice" class="info-panel">
    <h3>{{ selectedDevice.name }}</h3>
    <p v-if="selectedDevice.properties">状态：{{ selectedDevice.properties.status.getValue(viewer.clock.currentTime) }}</p>
  </div>
  <button class="control-button" @click="toggleDevices">{{ devicesVisible ? "隐藏设备" : "显示设备" }}</button>
  <button class="fly-button" @click="flyToGuangzhou">定位广州</button>
</template>

<style>
html, body, #app { margin: 0; width: 100%; height: 100%; overflow: hidden; }
</style>

<style scoped>
#cesiumContainer { width: 100vw; height: 100vh; }
.info-panel { position: absolute; top: 100px; left: 100px; background: white; padding: 20px; }
.control-button { position: absolute; top: 300px; right: 400px; }
.fly-button { position: absolute; top: 300px; right: 200px; }
</style>
