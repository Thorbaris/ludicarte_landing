<template>
  <section id="actividades" class="px-4 py-14 sm:px-6 lg:px-8">
    <div class="mx-auto max-w-6xl">
      <p class="eyebrow">🎨</p>
      <h2 class="titulo__seccion">¿Qué actividades realizamos?</h2>

      <ul class="flex flex-wrap justify-center gap-x-6 gap-y-10">
        <li
          v-for="activity in activities"
          :key="activity.name"
          data-solid
          class="activity block-card w-full max-w-sm p-7 sm:w-[calc(50%-0.75rem)] lg:w-[calc(33.333%-1rem)]"
          :style="{ '--edge': `var(--brand-${activity.color})`, '--tint': `var(--brand-${activity.color}-pastel)` }"
        >
          <div class="activity__icon" aria-hidden="true">{{ activity.icon }}</div>
          <h3 class="mt-5 text-center font-display text-2xl font-semibold leading-tight text-balance">
            {{ activity.name }}
          </h3>
          <ul class="activity__list mt-4 space-y-2 text-ink-soft">
            <li v-for="item in activity.items" :key="item">{{ item }}</li>
          </ul>
        </li>
      </ul>
    </div>
  </section>

  <section id="aprender-jugando" class="px-4 pb-16 pt-6 sm:px-6 lg:px-8">
    <div
      data-solid
      class="closing block-card mx-auto max-w-3xl px-7 py-10 text-center sm:px-12"
    >
      <p class="text-4xl" aria-hidden="true">💛</p>
      <h2 class="subtitulo__seccion mt-3">Aprender a través del juego</h2>
      <div class="space-y-4 text-lg leading-relaxed text-ink-soft">
        <p>
          Cada niño y niña tiene sus propios intereses, ritmos y formas de aprender. Por eso,
          nuestras actividades se adaptan a sus edades y necesidades, promoviendo la
          participación, la creatividad y el disfrute.
        </p>
        <p>
          En Casa LudicArte no buscamos solamente ocupar el tiempo libre, sino transformarlo
          en momentos de aprendizaje, descubrimiento y crecimiento.
        </p>
        <p class="font-semibold text-ink">
          ¡Porque aquí cada día tiene algo nuevo por crear, descubrir y aprender!
        </p>
      </div>
      <p class="mt-8 font-hand text-3xl font-bold text-brand-pink-ink sm:text-4xl">
        <span aria-hidden="true">🌈</span> Casa LudicArte – Donde aprender es un arte.
      </p>
    </div>
  </section>
</template>

<script setup>
const activities = [
  {
    icon: '📚',
    name: 'Lectura y lenguaje',
    color: 'blue',
    items: [
      'Lectura de cuentos y narraciones.',
      'Comprensión lectora y expresión oral.',
      'Juegos de palabras y actividades de escritura.',
    ],
  },
  {
    icon: '🧩',
    name: 'Juegos de aprendizaje',
    color: 'orange',
    items: [
      'Actividades de atención y memoria.',
      'Juegos de lógica y pensamiento matemático.',
      'Desafíos y dinámicas que estimulan la curiosidad.',
    ],
  },
  {
    icon: '🎨',
    name: 'Arte y creatividad',
    color: 'pink',
    items: [
      'Pintura, dibujo y manualidades.',
      'Creaciones con diferentes materiales y texturas.',
      'Actividades artísticas y expresión libre.',
    ],
  },
  {
    icon: '🌱',
    name: 'Naturaleza y exploración',
    color: 'green',
    items: [
      'Cuidado de plantas y del entorno.',
      'Exploración sensorial.',
      'Experiencias para fomentar el respeto por el medioambiente.',
    ],
  },
  {
    icon: '🎭',
    name: 'Recreación y convivencia',
    color: 'blue',
    items: [
      'Juegos grupales y actividades dirigidas.',
      'Música, expresión corporal y movimiento.',
      'Dinámicas que favorecen la socialización y el trabajo colaborativo.',
    ],
  },
  {
    icon: '✏️',
    name: 'Acompañamiento escolar',
    color: 'orange',
    items: [
      'Apoyo en tareas y actividades escolares.',
      'Refuerzo de habilidades de aprendizaje.',
      'Fomento de hábitos, autonomía y organización.',
    ],
  },
];
</script>

<style scoped>
.eyebrow {
  font-size: 2.4rem;
}

.activity {
  transition: transform 0.2s ease;
}

.activity:hover {
  transform: translateY(-6px) rotate(-1deg);
}

.activity:nth-child(even):hover {
  transform: translateY(-6px) rotate(1deg);
}

/* Mancha de pintura detrás del ícono */
.activity__icon {
  display: grid;
  place-items: center;
  width: 5.5rem;
  height: 5.5rem;
  margin: 0 auto;
  font-size: 2.6rem;
  background: var(--tint);
  border-radius: 46% 54% 58% 42% / 52% 44% 56% 48%;
  transition: border-radius 0.4s ease, transform 0.4s ease;
}

.activity:hover .activity__icon {
  border-radius: 56% 44% 42% 58% / 44% 56% 48% 52%;
  transform: scale(1.08) rotate(6deg);
}

/* Viñetas redondas con el color de la tarjeta */
.activity__list li {
  position: relative;
  padding-left: 1.4rem;
  line-height: 1.5;
}

.activity__list li::before {
  content: '';
  position: absolute;
  left: 0.2rem;
  top: 0.55em;
  width: 0.6rem;
  height: 0.6rem;
  border-radius: 999px;
  background: var(--edge);
}

.closing {
  --edge: var(--color-brand-orange);
}

@media (prefers-reduced-motion: reduce) {
  .activity,
  .activity__icon {
    transition: none;
  }
}
</style>
