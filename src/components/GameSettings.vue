<template>
  <!-- Jeu avec un réglage en plus (la précision des harmonies) : sur petit écran, le résumé du bandeau tient sur une ligne. -->
  <ion-page :class="$slots.extra ? 'crowded' : 'roomy'">
    <ion-content>
      <!-- Bandeau aux couleurs de la catégorie. Retour : toujours l'accueil (comme le bouton retour du téléphone). -->
      <game-hero :game="game" :title="title" back-label="Retour à l'accueil" @back="router.navigate('/home', 'back', 'replace')">
        <p class="summary">{{ SUMMARIES[game] }}</p>
        <!-- Ton parcours sur ce jeu : record du téléphone, parties terminées, meilleure médaille GOAT. -->
        <div class="stats">
          <button type="button" aria-label="Meilleur score sur ce téléphone" @click="explainRecord">🏆 <b>{{ record ? record.toLocaleString('fr-FR') : '—' }}</b> pts.</button>
          <span>🎮 <b>{{ plays }}</b> partie{{ plays > 1 ? 's' : '' }}</span>
          <span v-if="diamondShown(game)" :class="{ off: !goat }"><medal-dot kind="goat" :won="!!goat" :size="12" label="" aria-hidden="true" /> {{ goat ? `GOAT (${TIER_LABELS[goat].label.toLowerCase()})` : 'GOAT à gagner' }}</span>
        </div>
      </game-hero>

      <pill-tabs v-model="tab" :items="TABS" overlap />

      <div class="body">
        <!-- Jouer : le nombre de questions en pastilles, les niveaux en tuiles. -->
        <template v-if="tab === 'jouer'">
          <template v-if="questionCounts.length > 1">
            <h2>Questions</h2>
            <div class="chips" role="radiogroup" aria-label="Nombre de questions">
              <button v-for="n in questionCounts" :key="n" role="radio" :aria-checked="questions === n" :class="{ on: questions === n }" @click="questions = n">
                {{ n }}
              </button>
            </div>
            <p v-if="questions < MIN_REWARD_QUESTIONS" class="short-hint">À {{ questions }} questions, pas de médaille ni de GOAT : il en faut {{ MIN_REWARD_QUESTIONS }} au moins.</p>
          </template>

          <h2>Niveau</h2>
          <div class="levels" role="radiogroup" aria-label="Niveau">
            <button
              v-for="(cfg, key, i) in shownLevels"
              :key="key"
              role="radio"
              :aria-checked="level === key"
              class="level"
              :class="{ on: level === key, impossible: key === 'impossible' }"
              @click="level = String(key)"
            >
              <span class="level-head">
                <strong>{{ cfg.label }}</strong>
                <!-- Médaille du niveau : en couleur une fois gagnée (sans faute à ce niveau), en pointillés sinon. -->
                <medal-dot class="medal" :kind="tierOf(String(key), i)" :won="medalWon(String(key))" :size="18" />
              </span>
              <!-- Grand écran : la description dans la tuile (sur petit écran, celle du niveau choisi est sous les tuiles). -->
              <small class="tile-desc">
                {{ cfg.description }}
                <slot name="level-extra" :level="String(key)" />
              </small>
            </button>
          </div>
          <!-- La description du niveau choisi, une seule fois sous les tuiles : l'écran tient sans défiler. -->
          <p v-if="shownLevels[level]" class="level-desc">
            <b>{{ shownLevels[level].label }} :</b> {{ shownLevels[level].description }}
            <slot name="level-extra" :level="level" />
          </p>

          <!-- Réglage propre au jeu (la précision des harmonies). -->
          <slot name="extra" />
        </template>

        <!-- Règles : la présentation du jeu et le barème. -->
        <div v-else-if="tab === 'regles'" class="rules">
          <p v-for="line in INTROS[game]" :key="line">{{ line }}</p>
          <!-- Jeux sans questions (jusqu'à la première erreur) : leur barème est dans leur présentation. -->
          <p v-if="!['garde-tempo', 'lis-chante', 'lis-dis'].includes(game)">
            Chaque question démarre à 10&nbsp;000 points, qui baissent jusqu'à 100 : plus tu réponds vite, plus tu en gagnes.
            Réécouter ou utiliser le diapason coûte 200 points, et une mauvaise réponse n'en rapporte aucun.
          </p>
        </div>

        <!-- Records : les meilleurs scores du téléphone pour les réglages choisis. -->
        <div v-else class="records">
          <p class="board">{{ boardLabel }}</p>
          <ol v-if="records.length">
            <li v-for="(r, i) in records" :key="i">
              <rank-badge :rank="i + 1" />
              <span class="name">{{ r.name }}</span>
              <strong>{{ r.points.toLocaleString('fr-FR') }} <span class="pts">pts</span></strong>
            </li>
          </ol>
          <p v-else class="empty">Pas encore de score pour ces réglages : à toi de jouer !</p>
          <ion-button fill="clear" @click="router.push(scoresHref(board))">Voir tous les classements ›</ion-button>
        </div>
      </div>
    </ion-content>

    <!-- En bas, toujours à portée du pouce : l'essai d'une question et le départ. -->
    <ion-footer class="ion-no-border">
      <div class="actions">
        <button class="trial" @click="start(true)">Un<br />essai</button>
        <!-- Matchs (fonctionnalité en préparation) : jouer la partie comme un défi, que d'autres pourront relever. -->
        <button v-if="matchs" class="trial" @click="start(false, true)">⚔️<br />Défier</button>
        <!-- Sur l'onglet Règles : « Jouer » mène d'abord à l'onglet Jouer, pour choisir ses réglages. -->
        <button v-if="tab === 'regles'" class="start" @click="tab = 'jouer'">Jouer</button>
        <button v-else class="start" @click="start()">C'est parti&nbsp;!</button>
      </div>
    </ion-footer>
  </ion-page>
</template>

<script setup lang="ts">
import { withTrial } from '@/games/ready'
import { MIN_REWARD_QUESTIONS } from '@/games/questionCounts'
import { computed, ref, watch } from 'vue'
import { IonButton, IonContent, IonFooter, IonPage, toastController, useIonRouter } from '@ionic/vue'
import { useRoute } from 'vue-router'
import { bestScore, getScores, hasLocalScores, levelLabel, scoresHref, type Board, type GameId } from '@/games/highScores'
import { INTROS, SUMMARIES } from '@/games/intros'
import GameHero from './GameHero.vue'
import PillTabs from './PillTabs.vue'
import MedalDot from '@/components/MedalDot.vue'
import RankBadge from './RankBadge.vue'
import { featureEnabled } from '@/config/features'
import { matchesAvailable } from '@/games/matches'
import { newSeed } from '@/games/seed'
import { confirmSoundOn } from '@/audio/volume'
import { diamondShown, earnedTrophies, gamesPlayed, hasPlayed, levelMedalWon, TIER_LABELS, visibleLevels, type Tier } from '@/games/trophies'

/**
 * Écran de réglages d'un jeu : un bandeau à ses couleurs, trois onglets (Jouer, Règles, Records) et,
 * fixés en bas, « Un essai » et « C'est parti ! ». Nombre de questions et niveau sont mémorisés sur l'appareil.
 */
const props = defineProps<{
  title: string
  game: GameId
  levels: Record<string, { label: string; description: string }>
  questionCounts: readonly number[]
  /** Clé de stockage des derniers réglages choisis. */
  storageKey: string
  /** Écran de jeu, qui reçoit `questions` et `level` dans l'adresse. */
  playPath: string
  /** Lit des réglages enregistrés (avec repli sur les valeurs par défaut). */
  parse: (raw: { questions?: unknown; level?: unknown }) => { questions: number; level: string }
  /** Écran qui suit les réglages, s'il dépend du niveau (ex. l'écran diapason en expert) ; sinon `playPath`. */
  nextPath?: (settings: { questions: number; level: string }) => string
  /** Réglages propres au jeu, mémorisés avec les autres (la précision des harmonies). */
  extra?: Record<string, string>
  /** Niveau du classement, s'il diffère du niveau choisi (harmonies : niveau et précision). */
  boardLevel?: (level: string) => string
  /** Le jeu ne joue aucun son : pas besoin de vérifier le volume du téléphone. */
  silent?: boolean
}>()


const TABS = [
  { id: 'jouer', label: 'Jouer' },
  { id: 'regles', label: 'Règles' },
  { id: 'records', label: 'Records' },
] as const

// On repropose les derniers réglages choisis.
function loadSaved() {
  try {
    return props.parse(JSON.parse(localStorage.getItem(props.storageKey) ?? '{}'))
  } catch {
    return props.parse({})
  }
}

const saved = loadSaved()
// Le niveau Impossible n'apparaît qu'une fois débloqué.
const shownLevels = computed(() => visibleLevels(props.game, props.levels))
/** Jeu jamais joué et sans réglages enregistrés : on commence en douceur, au premier niveau et à 10 questions. */
function neverPlayed(): boolean {
  try {
    if (localStorage.getItem(props.storageKey) !== null) return false
  } catch {
    // Stockage indisponible : on s'en tient à l'historique des parties.
  }
  return !hasPlayed(props.game)
}
const FIRST_QUESTIONS = 10
const fresh = neverPlayed()
const questions = ref<number>(fresh && props.questionCounts.includes(FIRST_QUESTIONS) ? FIRST_QUESTIONS : saved.questions)
const firstLevel = Object.keys(shownLevels.value)[0]
const level = ref<string>(fresh && firstLevel ? firstLevel : saved.level in shownLevels.value ? saved.level : 'expert')
const router = useIonRouter()

// Première visite (aucune partie terminée, aucun score) : on ouvre sur les règles ; ensuite, directement sur Jouer.
const firstTime = () => !hasPlayed(props.game) && !hasLocalScores(props.game)
const tab = ref<'jouer' | 'regles' | 'records'>(firstTime() ? 'regles' : 'jouer')
// L'écran reste en mémoire : au retour (« Changer les réglages » après une partie), on revient sur Jouer.
const route = useRoute()
const ownPath = route.path
watch(
  () => route.path,
  (path) => {
    if (path === ownPath && !firstTime()) tab.value = 'jouer'
  },
)

// Médaille de chaque niveau (bronze, argent, or, couronne) : allumée après un questionnaire sans faute à ce niveau.
const TIERS: Tier[] = ['debutant', 'normal', 'expert', 'impossible']
const tierOf = (key: string, index: number): Tier => (TIERS.includes(key as Tier) ? (key as Tier) : TIERS[Math.min(index, 2)])
const keys = computed(() => Object.keys(shownLevels.value))
const medalWon = (key: string) => levelMedalWon(props.game, tierOf(key, keys.value.indexOf(key)))

/**
 * Niveau proposé : celui qui suit la plus haute médaille gagnée (le plus haut niveau si toutes le sont) ;
 * sans aucune médaille, le dernier niveau choisi.
 */
function suggestedLevel(fallback: string): string {
  const all = keys.value
  let top = -1
  all.forEach((key, i) => {
    if (medalWon(key)) top = i
  })
  if (top < 0) return fallback
  return all[Math.min(top + 1, all.length - 1)]
}
level.value = suggestedLevel(level.value)
// De retour après une partie : une nouvelle médaille fait passer au niveau suivant.
let wonCount = keys.value.filter(medalWon).length
watch(
  () => route.path,
  (path) => {
    if (path !== ownPath) return
    const won = keys.value.filter(medalWon).length
    if (won === wonCount) return
    wonCount = won
    level.value = suggestedLevel(level.value)
  },
)

// Bandeau : recalculé à chaque retour sur l'écran (après une partie).
const refresh = ref(0)
watch(() => route.path, (path) => path === ownPath && refresh.value++)
const record = computed(() => (refresh.value, bestScore(props.game)))

/** Le chiffre du bandeau ne dit pas ce qu'il compte : on l'explique quand on le touche. */
async function explainRecord() {
  const toast = await toastController.create({ message: 'Meilleur score sur ce téléphone', duration: 2000, position: 'top' })
  await toast.present()
}
const plays = computed(() => (refresh.value, gamesPlayed(props.game)))
const goat = computed(() => earnedTrophies.value[`goat-${props.game}`]?.tier)

const board = computed<Board>(() => ({ game: props.game, level: props.boardLevel?.(level.value) ?? level.value, questions: questions.value }))
const boardLabel = computed(() => `${levelLabel(board.value)}${props.questionCounts.length > 1 ? ` · ${questions.value} questions` : ''}`)
const records = computed(() => getScores(board.value).slice(0, 5))

const matchs = featureEnabled('matchs') && matchesAvailable

async function start(trial = false, challenge = false) {
  // Son du téléphone coupé : on prévient avant de lancer la partie (sauf jeu sans aucun son).
  if (!props.silent && !(await confirmSoundOn())) return
  const settings = { questions: questions.value, level: level.value }
  try {
    localStorage.setItem(props.storageKey, JSON.stringify({ ...settings, ...props.extra }))
  } catch {
    // Stockage indisponible : on joue quand même.
  }
  const path = props.nextPath?.(settings) ?? `${props.playPath}?questions=${settings.questions}&level=${settings.level}`
  // Défi : les questions viennent d'une graine, que l'adversaire recevra avec le code du match.
  router.push(challenge ? `${path}&graine=${newSeed()}&defi=1` : withTrial(path, trial))
}
</script>

<style scoped>
.summary {
  max-width: 400px;
  margin: 4px 0 0;
  font-size: 13px;
  line-height: 1.35;
  text-align: center;
}
.stats {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 6px;
  margin-top: 12px;
}
.stats span,
.stats button {
  padding: 5px 10px;
  border-radius: 12px;
  /* Fond et texte du thème : lisibles en clair comme en sombre. */
  background: var(--hw-surface, #fff);
  color: var(--ion-text-color);
  font-size: 12px;
  box-shadow: 0 1px 4px rgba(45, 48, 71, 0.08);
}
.stats button {
  border: none;
  font-family: inherit;
}
.stats b {
  font-size: 14px;
}
.stats .off {
  opacity: 0.7;
}
.body {
  max-width: 480px;
  margin: 0 auto;
  padding: 4px 16px 24px;
}
h2 {
  margin: 18px 0 8px;
  font-size: 13px;
  font-weight: 600;
  letter-spacing: 1px;
  text-transform: uppercase;
  color: var(--ion-color-medium);
}
.chips {
  display: flex;
  gap: 8px;
}
.chips button {
  flex: 1;
  padding: 10px 0;
  border: none;
  border-radius: 14px;
  background: var(--hw-surface, #fff);
  color: var(--ion-text-color);
  font-family: inherit;
  font-size: 16px;
  font-weight: 600;
  box-shadow: 0 2px 6px rgba(45, 48, 71, 0.06);
  cursor: pointer;
}
.short-hint {
  margin: 8px 0 0;
  font-size: 13px;
  color: var(--ion-color-medium);
}
.chips .on {
  background: var(--ion-color-primary);
  color: #fff;
  box-shadow: 0 6px 14px rgba(108, 92, 231, 0.35);
}
/* Niveaux : des tuiles en 2 colonnes, la médaille GOAT en haut à droite, des flammes pour la difficulté. */
.levels {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}
/* Une tuile par niveau, compacte : son nom et sa médaille sur une ligne. */
.level {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 6px;
  min-height: 46px;
  padding: 0 12px;
  border: none;
  border-radius: 18px;
  background: var(--hw-surface, #fff);
  color: var(--ion-text-color);
  font-family: inherit;
  text-align: left;
  box-shadow: 0 2px 8px rgba(45, 48, 71, 0.07);
  cursor: pointer;
}
.level strong {
  font-size: 16px;
}
.level-head {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 6px;
}
.tile-desc {
  display: none;
}
.level-desc {
  margin: 8px 2px 0;
  font-size: 13px;
  line-height: 1.35;
  color: var(--ion-color-medium);
}
.level-desc b {
  color: var(--ion-text-color);
}
.level-desc :slotted(*) {
  display: block;
  margin-top: 2px;
}
.level.on {
  outline: 3px solid var(--ion-color-primary);
  background: var(--hw-button-active);
}
/* Impossible : une tuile sombre, à part. */
.level.impossible {
  background: linear-gradient(135deg, #2d3047, #4b3fd1);
  color: #fff;
}
.level.impossible.on {
  outline-color: #f2c94c;
}
.rules p {
  margin: 14px 0 0;
  line-height: 1.5;
  font-size: 15px;
}
.records .board {
  margin: 16px 0 8px;
  font-weight: 600;
  color: var(--ion-color-medium);
}
.records ol {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 6px;
}
.records li {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 12px;
  border-radius: 14px;
  background: var(--hw-surface, #fff);
}
.records .rank {
  width: 26px;
  text-align: center;
}
.records .name {
  flex: 1;
}
.records .empty {
  color: var(--ion-color-medium);
}
.actions {
  display: flex;
  gap: 10px;
  max-width: 480px;
  margin: 0 auto;
  padding: 10px 16px calc(12px + var(--ion-safe-area-bottom, 0px));
  background: var(--ion-background-color);
}
.actions button {
  border: none;
  font-family: inherit;
  cursor: pointer;
}
.trial {
  width: 64px;
  border-radius: 18px;
  background: var(--hw-surface, #fff);
  color: var(--ion-color-primary);
  font-size: 13px;
  font-weight: 700;
  line-height: 1.15;
  box-shadow: 0 4px 10px rgba(45, 48, 71, 0.1);
}
.start {
  flex: 1;
  padding: 18px;
  border-radius: 18px;
  background: linear-gradient(135deg, #7d6cf2, #4b3fd1);
  color: #fff;
  font-size: 18px;
  font-weight: 700;
  letter-spacing: 1px;
  text-transform: uppercase;
  box-shadow: 0 10px 22px rgba(76, 63, 209, 0.35);
}
/* Petit écran (Samsung A10) : tout tient sans défiler, le bandeau garde sa taille. Le résumé complet est dans les règles. */
@media (max-height: 740px) {
  .summary {
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
    overflow: hidden;
  }
  .stats {
    margin-top: 8px;
  }
  .body {
    padding-bottom: 8px;
  }
  h2 {
    margin: 10px 0 6px;
  }
  .level {
    min-height: 42px;
  }
  .levels {
    gap: 8px;
  }
  .crowded .summary {
    -webkit-line-clamp: 1;
  }
  .crowded .body {
    padding-bottom: 0;
  }
  .crowded .level-desc {
    margin-top: 4px;
  }
  .crowded h2 {
    margin-top: 8px;
  }
  .level-desc {
    margin-top: 6px;
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
    overflow: hidden;
  }
}
/* Grand écran : la place en plus sert aux niveaux, qui retrouvent leur description dans leur tuile
   (un peu plus haut pour un jeu avec un réglage en plus, comme la précision des harmonies). */
@media (min-height: 820px) {
  .roomy .level {
    flex-direction: column;
    align-items: stretch;
    gap: 4px;
    min-height: 0;
    padding: 12px;
  }
  .roomy .level-head {
    flex: none;
  }
  .roomy .tile-desc {
    display: block;
    font-size: 12px;
    line-height: 1.3;
    color: var(--ion-color-medium);
  }
  .roomy .level.impossible .tile-desc {
    color: #cfc9f5;
  }
  .roomy .tile-desc :slotted(*) {
    display: block;
    margin-top: 2px;
  }
  .roomy .level-desc {
    display: none;
  }
}
@media (min-height: 980px) {
  .crowded .level {
    flex-direction: column;
    align-items: stretch;
    gap: 4px;
    min-height: 0;
    padding: 12px;
  }
  .crowded .level-head {
    flex: none;
  }
  .crowded .tile-desc {
    display: block;
    font-size: 12px;
    line-height: 1.3;
    color: var(--ion-color-medium);
  }
  .crowded .level.impossible .tile-desc {
    color: #cfc9f5;
  }
  .crowded .tile-desc :slotted(*) {
    display: block;
    margin-top: 2px;
  }
  .crowded .level-desc {
    display: none;
  }
}
</style>
