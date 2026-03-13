<template>
  <section class="process">
    <div class="process__inner">
      <div class="process__image">
        <img src="https://picsum.photos/seed/mountain-process/900/600" alt="Mountain landscape" />
        <div class="process__image-overlay"></div>
      </div>

      <div class="process__content">
        <span class="section-label">Featured</span>
        <h2 class="process__heading">Ticket ordering<br />process</h2>
        <p class="process__subtext">
          Simple steps to get you on your way to the adventure of a lifetime.
        </p>

        <ol class="process__steps">
          <li v-for="(step, i) in steps" :key="i" class="process__step">
            <div class="process__step-number">{{ String(i + 1).padStart(2, '0') }}</div>
            <div class="process__step-body">
              <h4 class="process__step-title">{{ step.title }}</h4>
              <p class="process__step-desc">{{ step.desc }}</p>
            </div>
          </li>
        </ol>
      </div>
    </div>
  </section>
</template>

<script setup>
const steps = [
  {
    title: 'Pick your destination',
    desc: 'Choose from hundreds of handpicked destinations around the world.'
  },
  {
    title: 'Book a flight',
    desc: 'Select your preferred flight options and travel dates with ease.'
  },
  {
    title: 'Make payment',
    desc: 'Securely pay online with multiple payment options available.'
  },
  {
    title: 'Take a tour',
    desc: 'Enjoy your trip with our expert guides and premium services.'
  }
]
</script>

<style scoped>
.process {
  min-height: 520px;
}

.process__inner {
  display: grid;
  grid-template-columns: 1fr 1fr;
  min-height: 520px;
}

.process__image {
  position: relative;
  overflow: hidden;
}

.process__image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.process__image-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(to right, transparent 60%, rgba(28, 58, 28, 0.15));
}

.process__content {
  background: var(--color-primary);
  padding: 70px 64px;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.process__content .section-label {
  color: var(--color-accent);
  opacity: 0.8;
}

.process__heading {
  font-size: clamp(26px, 3vw, 38px);
  font-weight: 800;
  color: #ffffff;
  line-height: 1.2;
  margin-bottom: 16px;
}

.process__subtext {
  font-size: 14px;
  color: rgba(255,255,255,0.6);
  margin-bottom: 40px;
  line-height: 1.7;
}

.process__steps {
  display: flex;
  flex-direction: column;
  gap: 28px;
}

.process__step {
  display: flex;
  gap: 20px;
  align-items: flex-start;
}

.process__step-number {
  flex-shrink: 0;
  width: 40px;
  height: 40px;
  background: rgba(200, 217, 74, 0.15);
  border: 1px solid rgba(200, 217, 74, 0.35);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
  font-weight: 700;
  color: var(--color-accent);
}

.process__step-body {
  flex: 1;
}

.process__step-title {
  font-size: 15px;
  font-weight: 700;
  color: #fff;
  margin-bottom: 4px;
}

.process__step-desc {
  font-size: 13px;
  color: rgba(255,255,255,0.55);
  line-height: 1.6;
}
</style>
