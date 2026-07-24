<script setup lang="ts">
import PixelBlast from '../components/PixelBlast.vue'
</script>

<template>
  <div class="w-full h-full relative overflow-hidden bg-white">
    <!-- Background PixelBlast WebGL component -->
    <div class="pixel-blast-wrapper absolute inset-0 z-1 pointer-events-auto">
      <PixelBlast
        variant="square"
        :pixelSize="4"
        color="#34C759"
        :patternScale="2"
        :patternDensity="1"
        :pixelSizeJitter="0"
        enableRipples
        :rippleSpeed="0.4"
        :rippleThickness="0.12"
        :rippleIntensityScale="1.5"
        :liquid="false"
        :liquidStrength="0.12"
        :liquidRadius="1.2"
        :liquidWobbleSpeed="5"
        :speed="0.5"
        :edgeFade="0.25"
        transparent
      />
    </div>
    
    <!-- Hero content overlay -->
    <div class="header-overlay absolute inset-0 z-2 pointer-events-none flex items-center justify-center px-12">
      <div class="header-content-wrapper pointer-events-auto w-full max-w-[1120px] flex flex-row items-center justify-between gap-12">
        <div class="header-text-side flex-1.2 flex flex-col items-start text-left">
          <slot />
        </div>
        <div class="header-image-side flex-0.8 flex justify-end items-center">
          <img src="/assets/TheGenesis.png" alt="The Genesis Workshop" class="genesis-image" />
        </div>
      </div>
    </div>
  </div>
</template>
