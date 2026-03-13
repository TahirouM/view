<template>
  <section class="tours" id="tours">
    <div class="container">
      <div class="tours__header">
        <span class="section-label">Popular</span>
        <h2 class="tours__heading">Discover our most popular tours!</h2>
        <p class="tours__subheading">
          Handpicked journeys crafted for unforgettable memories and unique experiences around the globe.
        </p>
      </div>

      <div class="tours__grid">
        <div v-for="tour in tours" :key="tour.name" class="tour-card">
          <div class="tour-card__img-wrap">
            <img :src="tour.image" :alt="tour.name" />
            <span class="tour-card__badge">{{ tour.badge }}</span>
          </div>
          <div class="tour-card__body">
            <div class="tour-card__stars">
              <svg v-for="i in 5" :key="i" width="12" height="12" viewBox="0 0 24 24" :fill="i <= tour.rating ? '#c8d94a' : '#e0e0e0'">
                <path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/>
              </svg>
              <span class="tour-card__rating-text">{{ tour.rating }}.0</span>
            </div>
            <h3 class="tour-card__name">{{ tour.name }}</h3>
            <div class="tour-card__meta">
              <span class="tour-card__duration">
                <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>
                {{ tour.duration }}
              </span>
            </div>
            <div class="tour-card__footer">
              <div class="tour-card__price">
                <span class="tour-card__price-from">from</span>
                <span class="tour-card__price-amount">${{ tour.price }}</span>
                <span class="tour-card__price-per">/pax</span>
              </div>
              <button class="tour-card__btn">
                <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M5 12h14M12 5l7 7-7 7"/></svg>
              </button>
            </div>
          </div>
        </div>
      </div>

      <div class="tours__action">
        <button class="btn-primary">
          View All
          <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M5 12h14M12 5l7 7-7 7"/></svg>
        </button>
      </div>
    </div>
  </section>
</template>

<script setup>
const tours = [
  {
    name: 'World Tour',
    image: 'https://picsum.photos/seed/worldtour/500/350',
    badge: 'Best Seller',
    rating: 5,
    duration: '14 Days',
    price: '1,200'
  },
  {
    name: 'Monster Race',
    image: 'https://picsum.photos/seed/monster/500/350',
    badge: 'Adventure',
    rating: 4,
    duration: '7 Days',
    price: '850'
  },
  {
    name: 'Rainforest',
    image: 'https://picsum.photos/seed/rainforest/500/350',
    badge: 'Nature',
    rating: 5,
    duration: '10 Days',
    price: '970'
  },
  {
    name: 'Gacha Safari',
    image: 'https://picsum.photos/seed/safari/500/350',
    badge: 'Wildlife',
    rating: 4,
    duration: '8 Days',
    price: '1,050'
  }
]
</script>

<style scoped>
.tours {
  padding: 0 0 90px;
  background: var(--color-bg-light);
  padding-top: 70px;
}

.tours__header {
  text-align: center;
  max-width: 560px;
  margin: 0 auto 48px;
}

.tours__heading {
  font-size: clamp(22px, 3vw, 32px);
  font-weight: 700;
  line-height: 1.25;
  color: var(--color-text);
  margin-top: 6px;
  margin-bottom: 14px;
}

.tours__subheading {
  font-size: 14px;
  color: var(--color-text-muted);
  line-height: 1.7;
}

.tours__grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
  margin-bottom: 48px;
}

.tour-card {
  background: #fff;
  border-radius: var(--radius-lg);
  overflow: hidden;
  box-shadow: 0 2px 16px rgba(0,0,0,0.07);
  transition: transform 0.3s, box-shadow 0.3s;
}

.tour-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 32px rgba(0,0,0,0.12);
}

.tour-card__img-wrap {
  position: relative;
  height: 180px;
}

.tour-card__img-wrap img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.tour-card__badge {
  position: absolute;
  top: 12px;
  left: 12px;
  background: rgba(255,255,255,0.92);
  font-size: 10px;
  font-weight: 700;
  color: var(--color-primary);
  padding: 4px 10px;
  border-radius: var(--radius-full);
}

.tour-card__body {
  padding: 16px 18px 18px;
}

.tour-card__stars {
  display: flex;
  align-items: center;
  gap: 2px;
  margin-bottom: 8px;
}

.tour-card__rating-text {
  font-size: 11px;
  font-weight: 600;
  color: var(--color-text-muted);
  margin-left: 4px;
}

.tour-card__name {
  font-size: 16px;
  font-weight: 700;
  color: var(--color-text);
  margin-bottom: 8px;
}

.tour-card__meta {
  margin-bottom: 14px;
}

.tour-card__duration {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  font-size: 12px;
  color: var(--color-text-muted);
}

.tour-card__footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.tour-card__price {
  display: flex;
  align-items: baseline;
  gap: 3px;
}

.tour-card__price-from {
  font-size: 11px;
  color: var(--color-text-muted);
}

.tour-card__price-amount {
  font-size: 18px;
  font-weight: 800;
  color: var(--color-primary);
}

.tour-card__price-per {
  font-size: 11px;
  color: var(--color-text-muted);
}

.tour-card__btn {
  width: 34px;
  height: 34px;
  border-radius: 50%;
  background: var(--color-accent);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--color-primary);
  font-family: var(--font-body);
  border: none;
  cursor: pointer;
  transition: background 0.2s;
}

.tour-card__btn:hover {
  background: var(--color-accent-dark);
}

.tours__action {
  display: flex;
  justify-content: center;
}
</style>
