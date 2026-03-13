<template>
  <section class="destinations" id="destinations">
    <div class="container">
      <div class="destinations__header">
        <span class="section-label">Explore</span>
        <h2 class="destinations__heading">Our tailored destinations<br />just for you</h2>
      </div>

      <div class="destinations__grid">
        <div
          v-for="dest in destinations"
          :key="dest.name"
          :class="['dest-card', dest.wide ? 'dest-card--wide' : '']"
        >
          <img :src="dest.image" :alt="dest.name" />
          <div class="dest-card__overlay">
            <span class="dest-card__name">{{ dest.name }}</span>
            <button class="dest-card__btn">
              Explore
              <svg width="11" height="11" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M5 12h14M12 5l7 7-7 7"/></svg>
            </button>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const destinations = [
  {
    name: 'Africa',
    image: 'https://picsum.photos/seed/africa1/700/450',
    wide: true
  },
  {
    name: 'Brazil',
    image: 'https://picsum.photos/seed/brazil/500/450',
    wide: false
  },
  {
    name: 'Iceland',
    image: 'https://picsum.photos/seed/iceland2/500/450',
    wide: false
  },
  {
    name: 'Indonesia',
    image: 'https://picsum.photos/seed/indonesia2/500/450',
    wide: false
  },
  {
    name: 'Africa',
    image: 'https://picsum.photos/seed/africa2/500/450',
    wide: false
  }
]
</script>

<style scoped>
.destinations {
  padding: 0 0 90px;
  background: var(--color-bg);
}

.destinations__header {
  margin-bottom: 36px;
  text-align: center;
}

.destinations__heading {
  font-size: clamp(22px, 3vw, 32px);
  font-weight: 700;
  line-height: 1.25;
  color: var(--color-text);
  margin-top: 6px;
}

.destinations__grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: auto auto;
  gap: 16px;
}

.dest-card {
  position: relative;
  border-radius: var(--radius-lg);
  overflow: hidden;
  height: 220px;
}

.dest-card--wide {
  grid-column: span 2;
}

.dest-card img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.4s ease;
}

.dest-card:hover img {
  transform: scale(1.05);
}

.dest-card__overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(to top, rgba(0,0,0,0.55) 0%, transparent 60%);
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  padding: 16px 20px;
}

.dest-card__name {
  color: #fff;
  font-size: 16px;
  font-weight: 700;
}

.dest-card__btn {
  background: var(--color-accent);
  color: var(--color-primary);
  font-size: 11px;
  font-weight: 700;
  padding: 7px 16px;
  border-radius: var(--radius-full);
  display: flex;
  align-items: center;
  gap: 5px;
  font-family: var(--font-body);
  cursor: pointer;
  border: none;
  transition: background 0.2s;
}

.dest-card__btn:hover {
  background: var(--color-accent-dark);
}
</style>
