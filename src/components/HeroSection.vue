<template>
  <section class="hero">
    <div class="hero__bg">
      <img src="https://picsum.photos/seed/hero-forest/1600/900" alt="Hero background" class="hero__bg-img" />
      <div class="hero__overlay"></div>
    </div>

    <div class="hero__content container">
      <div class="hero__text">
        <p class="hero__tagline">Best Travel Agency</p>
        <h1 class="hero__heading">Overseas<br />Holiday<br />Solutions.</h1>
        <button class="btn-accent hero__cta">
          Explore
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M5 12h14M12 5l7 7-7 7"/></svg>
        </button>
      </div>
    </div>

    <div class="hero__stats container">
      <div class="hero__stats-inner">
        <div class="hero__stat">
          <span class="hero__stat-number">500+</span>
          <span class="hero__stat-label">Tours Available</span>
        </div>
        <div class="hero__stat-divider"></div>
        <div class="hero__stat">
          <span class="hero__stat-number">120+</span>
          <span class="hero__stat-label">Destinations</span>
        </div>
        <div class="hero__stat-divider"></div>
        <div class="hero__stat">
          <span class="hero__stat-number">15k+</span>
          <span class="hero__stat-label">Happy Customers</span>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  position: relative;
  height: 100vh;
  min-height: 600px;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  overflow: hidden;
}

.hero__bg {
  position: absolute;
  inset: 0;
}

.hero__bg-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.hero__overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to bottom,
    rgba(10, 20, 10, 0.25) 0%,
    rgba(10, 20, 10, 0.55) 100%
  );
}

.hero__content {
  position: relative;
  z-index: 2;
  padding-bottom: 120px;
}

.hero__tagline {
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 3px;
  text-transform: uppercase;
  color: rgba(255,255,255,0.75);
  margin-bottom: 16px;
}

.hero__heading {
  font-size: clamp(42px, 6vw, 72px);
  font-weight: 800;
  line-height: 1.1;
  color: #ffffff;
  margin-bottom: 32px;
  letter-spacing: -1px;
}

.hero__cta {
  font-size: 13px;
}

.hero__stats {
  position: relative;
  z-index: 2;
  padding-bottom: 0;
}

.hero__stats-inner {
  background: rgba(255,255,255,0.12);
  backdrop-filter: blur(12px);
  border-top: 1px solid rgba(255,255,255,0.2);
  display: flex;
  align-items: center;
  padding: 24px 48px;
  gap: 0;
}

.hero__stat {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
}

.hero__stat-number {
  font-size: 26px;
  font-weight: 800;
  color: #fff;
}

.hero__stat-label {
  font-size: 12px;
  color: rgba(255,255,255,0.7);
  font-weight: 400;
}

.hero__stat-divider {
  width: 1px;
  height: 40px;
  background: rgba(255,255,255,0.25);
  margin: 0 20px;
}
</style>
