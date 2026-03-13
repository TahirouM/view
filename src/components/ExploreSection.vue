<template>
  <section class="explore">
    <div class="container">
      <div class="explore__header">
        <div class="explore__header-left">
          <span class="section-label">Tour</span>
          <h2 class="explore__heading">Come here and explore the<br />beautiful places here.</h2>
        </div>
        <button class="btn-primary explore__cta">
          Book Now
          <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M5 12h14M12 5l7 7-7 7"/></svg>
        </button>
      </div>

      <div class="explore__grid">
        <div class="explore__card explore__card--wide">
          <img src="https://picsum.photos/seed/indonesia/700/400" alt="Indonesia" />
          <div class="explore__card-label">
            <svg width="12" height="12" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5c-1.38 0-2.5-1.12-2.5-2.5s1.12-2.5 2.5-2.5 2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5z"/></svg>
            Indonesia
          </div>
        </div>
        <div class="explore__card">
          <img src="https://picsum.photos/seed/thailand/500/400" alt="Thailand" />
          <div class="explore__card-label">
            <svg width="12" height="12" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5c-1.38 0-2.5-1.12-2.5-2.5s1.12-2.5 2.5-2.5 2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5z"/></svg>
            Thailand
          </div>
        </div>
        <div class="explore__card">
          <img src="https://picsum.photos/seed/iceland/500/400" alt="Iceland" />
          <div class="explore__card-label">
            <svg width="12" height="12" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5c-1.38 0-2.5-1.12-2.5-2.5s1.12-2.5 2.5-2.5 2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5z"/></svg>
            Iceland
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.explore {
  padding: 90px 0 80px;
  background: var(--color-bg);
}

.explore__header {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  margin-bottom: 40px;
}

.explore__heading {
  font-size: clamp(22px, 3vw, 32px);
  font-weight: 700;
  line-height: 1.25;
  color: var(--color-text);
  margin-top: 6px;
}

.explore__cta {
  flex-shrink: 0;
  margin-bottom: 4px;
}

.explore__grid {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr;
  gap: 16px;
}

.explore__card {
  position: relative;
  border-radius: var(--radius-lg);
  overflow: hidden;
  height: 240px;
}

.explore__card--wide {
  height: 240px;
}

.explore__card img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.4s ease;
}

.explore__card:hover img {
  transform: scale(1.05);
}

.explore__card-label {
  position: absolute;
  bottom: 16px;
  left: 16px;
  background: rgba(255,255,255,0.92);
  backdrop-filter: blur(6px);
  padding: 6px 14px;
  border-radius: var(--radius-full);
  font-size: 12px;
  font-weight: 600;
  color: var(--color-primary);
  display: flex;
  align-items: center;
  gap: 5px;
}
</style>
