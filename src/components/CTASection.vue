<template>
  <section class="cta">
    <div class="cta__bg">
      <img src="https://picsum.photos/seed/mountain-cta/1600/700" alt="Mountain CTA" />
      <div class="cta__overlay"></div>
    </div>
    <div class="cta__content container">
      <span class="section-label cta__label">Featured</span>
      <h2 class="cta__heading">
        Explore your favorite places<br />
        and book your tickets now
      </h2>
      <button class="btn-accent cta__btn">
        Explore
        <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M5 12h14M12 5l7 7-7 7"/></svg>
      </button>
    </div>
  </section>
</template>

<style scoped>
.cta {
  position: relative;
  padding: 110px 0;
  overflow: hidden;
}

.cta__bg {
  position: absolute;
  inset: 0;
}

.cta__bg img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.cta__overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(to bottom, rgba(15,30,15,0.45), rgba(15,30,15,0.65));
}

.cta__content {
  position: relative;
  z-index: 2;
  text-align: center;
}

.cta__label {
  color: rgba(255,255,255,0.65);
}

.cta__heading {
  font-size: clamp(26px, 4vw, 46px);
  font-weight: 800;
  color: #ffffff;
  line-height: 1.2;
  margin-bottom: 36px;
}

.cta__btn {
  font-size: 14px;
  padding: 14px 32px;
}
</style>
