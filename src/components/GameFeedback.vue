<template>
  <!-- Message après une réponse : juste ou faux, l'explication, puis la suite (barre, « J'ai compris » ou glisser). -->
  <div class="feedback" :class="[quiz.feedback.value?.correct ? 'ok' : 'ko', { reserved: reserve }]" aria-live="polite">
    <template v-if="quiz.feedback.value">
      <strong v-if="endless">{{ quiz.feedback.value.correct ? 'Palier tenu !' : 'Perdu !' }}</strong>
      <strong v-else>{{ quiz.feedback.value.correct ? 'Bonne réponse !' : 'Mauvaise réponse' }}</strong>
      <span v-if="quiz.feedback.value.message">{{ quiz.feedback.value.message }}</span>
      <!-- Passage automatique : une barre se remplit jusqu'à la question suivante. -->
      <!-- Essai : pas de question suivante, on revient aux réglages quand on a compris. -->
      <ion-button v-if="quiz.trial" class="understood" @click="emit('understood')">J'ai compris</ion-button>
      <span
        v-else-if="advanceBar"
        :key="quiz.number.value"
        class="advance-bar"
        :style="{ animationDuration: `${advanceBar}ms` }"
        aria-hidden="true"
      />
      <button v-if="swipeToNext && !quiz.trial" class="next-hint" @click="quiz.next()">
        Glisse vers la gauche pour {{ quiz.number.value < quiz.total ? 'la question suivante' : 'voir ton score' }} ›
      </button>
      <!-- Première question : un doigt qui glisse vers la gauche, pour montrer le geste. Il ne gêne pas le glissement. -->
      <div v-if="swipeToNext && !quiz.trial && quiz.number.value === 1" class="swipe-coach" aria-hidden="true">
        <span class="trail" />
        <span class="hand">👆</span>
      </div>
    </template>
  </div>
</template>

<script setup lang="ts">
import { IonButton } from '@ionic/vue'
import type { useQuiz } from '@/composables/useQuiz'

defineProps<{
  quiz: ReturnType<typeof useQuiz<unknown>>
  endless?: boolean
  advanceBar?: number
  swipeToNext?: boolean
  /** Garder la place du message avant la réponse : rien ne bouge à l'écran quand il apparaît. */
  reserve?: boolean
}>()
const emit = defineEmits<{ understood: [] }>()
</script>

<style scoped>
.feedback {
  min-height: 64px;
  margin-top: 20px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
  font-size: 18px;
  text-align: center;
}
/* Pas de place réservée au message tant qu'on n'a pas répondu : le bas de l'écran (ex. Valider) reste visible. */
.feedback:empty:not(.reserved) {
  min-height: 0;
  margin-top: 0;
}
/* Place réservée : la hauteur d'un message de deux lignes et de la ligne « Glisse vers la gauche ». */
.feedback.reserved {
  min-height: 120px;
}
.feedback.ok strong {
  color: var(--ion-color-success);
}
.feedback.ko strong {
  color: var(--ion-color-danger);
}
.understood {
  margin-top: 12px;
  --border-radius: 0;
  font-weight: 700;
}
.advance-bar {
  position: relative;
  overflow: hidden;
  width: 160px;
  height: 4px;
  margin-top: 10px;
  border-radius: 2px;
  background: rgba(108, 92, 231, 0.18);
}
.advance-bar::after {
  content: '';
  position: absolute;
  inset: 0;
  background: var(--ion-color-primary);
  transform-origin: left;
  transform: scaleX(0);
  animation: advance linear forwards;
  animation-duration: inherit;
}
@keyframes advance {
  to {
    transform: scaleX(1);
  }
}
.next-hint {
  margin-top: 12px;
  background: none;
  border: none;
  color: var(--ion-color-medium);
  font-size: 14px;
  cursor: pointer;
}
/* Le doigt qui montre le geste : une pastille violette au milieu de l'écran, où le doigt glisse de droite à gauche. */
.swipe-coach {
  position: fixed;
  left: 50%;
  top: 45%;
  z-index: 15;
  width: 150px;
  height: 84px;
  margin-left: -75px;
  border-radius: 42px;
  background: rgba(108, 92, 231, 0.92);
  box-shadow: 0 12px 30px rgba(76, 63, 209, 0.35);
  pointer-events: none;
  animation: coach-in 0.3s ease-out;
}
.swipe-coach .hand {
  position: absolute;
  top: 18px;
  left: 50%;
  font-size: 42px;
  line-height: 1;
  animation: swipe-hand 1.4s ease-in-out infinite;
}
.swipe-coach .trail {
  position: absolute;
  top: 30px;
  left: 50%;
  height: 6px;
  border-radius: 3px;
  background: rgba(255, 255, 255, 0.6);
  animation: swipe-trail 1.4s ease-in-out infinite;
}
@keyframes swipe-hand {
  0% {
    transform: translateX(20px);
    opacity: 0;
  }
  15% {
    opacity: 1;
  }
  70% {
    transform: translateX(-60px);
    opacity: 1;
  }
  100% {
    transform: translateX(-60px);
    opacity: 0;
  }
}
@keyframes swipe-trail {
  0% {
    width: 0;
    transform: translateX(30px);
    opacity: 0;
  }
  15% {
    opacity: 1;
  }
  70% {
    width: 80px;
    transform: translateX(-50px);
    opacity: 1;
  }
  100% {
    width: 80px;
    transform: translateX(-50px);
    opacity: 0;
  }
}
@keyframes coach-in {
  from {
    transform: scale(0.6);
    opacity: 0;
  }
}
/* Petit écran (Samsung A10) : le message reste à l'écran, sous les réponses. */
@media (max-height: 740px) {
  .feedback {
    min-height: 48px;
    margin-top: 8px;
    gap: 2px;
    font-size: 16px;
    line-height: 1.2;
  }
  .feedback.reserved {
    min-height: 74px;
  }
  .next-hint {
    margin-top: 2px;
    font-size: 13px;
  }
  .advance-bar {
    margin-top: 4px;
  }
}
</style>
