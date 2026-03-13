<template>
  <div id="app">
    <NavBar />
    <HeroSection />
    <ExploreSection />
    <DestinationsSection />
    <ToursSection />
    <ProcessSection />
    <CTASection />
    <FooterSection />
  </div>
</template>

<script setup>
import NavBar from './components/NavBar.vue'
import HeroSection from './components/HeroSection.vue'
import ExploreSection from './components/ExploreSection.vue'
import DestinationsSection from './components/DestinationsSection.vue'
import ToursSection from './components/ToursSection.vue'
import ProcessSection from './components/ProcessSection.vue'
import CTASection from './components/CTASection.vue'
import FooterSection from './components/FooterSection.vue'
</script>

<style>
#app {
  min-height: 100vh;
}
</style>
