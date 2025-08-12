<template>
  <div class="text-light font-sulphur">
    <div v-if="isTooSmall" class="absolute top-0 left-0 w-full h-full flex flex-col z-90 text-center justify-center text-xl p-5">
      <p>Cette simulation n’est pas accessible sur les appareils mobiles.</p>
      <p>Pour une expérience optimale, veuillez utiliser une tablette ou un écran plus large.</p>
      <p>Pensez à augmenter la luminosité de votre écran et à tamiser l’éclairage ambiant.</p>
    </div>
    <RouterView v-else />
  </div>
</template>

<script setup>
import { RouterLink, RouterView } from 'vue-router'
import { ref, onMounted, onBeforeUnmount } from 'vue'

const isTooSmall = ref(window.innerWidth < 768)

const handleResize = () => {
  isTooSmall.value = window.innerWidth < 768
}

onMounted(() => {
  window.addEventListener('resize', handleResize)
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', handleResize)
})

</script>

<style lang="scss">
:root {
  height: 100vh;
  width: full;
  background: theme('colors.gradient');
}

.sp-light {
  font-family: "Sulphur Point", sans-serif;
  font-weight: 300;
  font-style: normal;
}

.sp-regular {
  font-family: "Sulphur Point", sans-serif;
  font-weight: 400;
  font-style: normal;
}

.sp-bold {
  font-family: "Sulphur Point", sans-serif;
  font-weight: 700;
  font-style: normal;
}

.btn {
  border-radius: 50%;
  background: linear-gradient(145deg, #23222a, #1e1d23);
  box-shadow:  4px 4px 16px #1c1b21,
              -4px -4px 16px #26252d;
  transition: all 0.3s ease-in-out;
  &:hover {
    background: linear-gradient(145deg, #1e1d23, #23222a);
  }
  &.active {
    box-shadow: inset 4px 4px 16px #1c1b21,
                inset -4px -4px 16px #26252d;
  }
  &--s {
    border-radius: 10%;
    background: linear-gradient(145deg, #32303d, #2a2933);
    box-shadow:  2px 2px 6px #282630,
                -2px -2px 6px #363442;
    &:hover {
      background: linear-gradient(145deg, #2a2933, #32303d);
    }
    &.active {
      box-shadow: inset 2px 2px 6px #282630,
                  inset -2px -2px 6px #363442;
    }
  }
}

</style>
