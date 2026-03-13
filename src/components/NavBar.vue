<template>
  <nav class="navbar">
    <div class="navbar__inner container">
      <a href="#" class="navbar__logo">DOLAVAN</a>
      <ul class="navbar__links">
        <li><a href="#" class="navbar__link active">Home</a></li>
        <li><a href="#destinations" class="navbar__link">Destinations</a></li>
        <li><a href="#tours" class="navbar__link">Tour</a></li>
        <li><a href="#contact" class="navbar__link">Contact</a></li>
      </ul>
      <button class="btn-primary navbar__cta">Book Now</button>
    </div>
  </nav>
</template>

<style scoped>
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 100;
  padding: 20px 0;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(8px);
  border-bottom: 1px solid rgba(0,0,0,0.06);
}

.navbar__inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.navbar__logo {
  font-size: 18px;
  font-weight: 800;
  letter-spacing: 2px;
  color: var(--color-primary);
  text-transform: uppercase;
}

.navbar__links {
  display: flex;
  align-items: center;
  gap: 36px;
}

.navbar__link {
  font-size: 13px;
  font-weight: 500;
  color: var(--color-text-light);
  transition: color 0.2s;
  position: relative;
}

.navbar__link:hover,
.navbar__link.active {
  color: var(--color-primary);
}

.navbar__link.active::after {
  content: '';
  position: absolute;
  bottom: -4px;
  left: 0;
  right: 0;
  height: 2px;
  background: var(--color-accent);
  border-radius: 2px;
}

.navbar__cta {
  font-size: 12px;
  padding: 10px 22px;
}
</style>
