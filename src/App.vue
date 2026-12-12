<script setup lang="ts">
import { ref, onUnmounted } from "vue";
const night = ref(false);
const playing = ref(false);
const stars = Array.from({ length: 45 }, () => ({
  left: Math.random() * 99 + "%",
  top: Math.random() * 98 + "%",
  animationDelay: -Math.random() * 5 + "s",
}));
let ctx: AudioContext;
let timer: number;
let n = 0;
function note() {
  let o = ctx.createOscillator(),
    g = ctx.createGain(),
    t = ctx.currentTime;
  o.frequency.value = [
    196, 294, 370, 440, 247, 330, 392, 494, 164.81, 247, 330, 392, 146.83, 220,
    294, 370,
  ][n++ % 16]!;
  g.gain.setValueAtTime(0, t);
  g.gain.linearRampToValueAtTime(0.055, t + 0.09);
  g.gain.exponentialRampToValueAtTime(0.0001, t + 3);
  o.connect(g).connect(ctx.destination);
  o.start();
  o.stop(t + 3);
}
function stopMusic() {
  if (!playing.value) return;
  window.clearInterval(timer);
  void ctx.close();
  playing.value = false;
}
function toggleMusic() {
  if (playing.value) return stopMusic();
  ctx = new AudioContext();
  playing.value = true;
  note();
  timer = window.setInterval(note, 480);
}
onUnmounted(stopMusic);
</script>
<template>
  <svg style="display: none">
    <symbol id="git" viewBox="0 0 24 24">
      <path
        d="M12 .5a12 12 0 0 0-3.8 23.4c.6.1.8-.3.8-.6v-2.2c-3.4.7-4.1-1.4-4.1-1.4-.5-1.4-1.3-1.8-1.3-1.8-1.1-.7.1-.7.1-.7 1.2.1 1.8 1.3 1.8 1.3 1.1 1.9 2.8 1.4 3.5 1 .1-.8.4-1.3.8-1.6-2.7-.3-5.5-1.3-5.5-6a4.7 4.7 0 0 1 1.3-3.2c-.1-.3-.6-1.5.1-3.2 0 0 1-.3 3.3 1a11 11 0 0 1 6 0c2.3-1.3 3.3-1 3.3-1 .7 1.7.2 2.9.1 3.2a4.7 4.7 0 0 1 1.3 3.2c0 4.7-2.8 5.7-5.5 6 .5.4.8 1.1.8 2.2v3.2c0 .3.2.7.8.6A12 12 0 0 0 12 .5"
      />
    </symbol>
  </svg>
  <div id="home" :class="{ night }">
    <i v-for="(style, index) in stars" :key="index" :style="style"></i>
    <div class="art"></div>

    <div class="tools">
      <button
        @click="toggleMusic"
        :aria-pressed="playing"
        aria-label="Ambient music"
        title="Ambient music"
      >
        <svg viewBox="0 0 24 24">
          <path d="M2 9h4l5-5h2v16h-2l-5-5H2Z" />
          <path
            id="waves"
            stroke="currentColor"
            fill="none"
            stroke-width="2"
            :d="playing ? 'M16 8q4 4 0 8M19 5q7 7 0 14' : 'M16 9l6 6m0-6-6 6'"
          />
        </svg></button
      ><button
        @click="night = !night"
        :aria-pressed="night"
        aria-label="Night mode"
        title="Night mode"
      >
        <svg viewBox="0 0 24 24">
          <path
            id="moon"
            :d="
              night
                ? 'M9 7h6v2h2v6h-2v2H9v-2H7V9h2zm2-6h2v4h-2zm0 18h2v4h-2zM1 11h4v2H1zm18 0h4v2h-4zM4 4h3v3H4zm13 0h3v3h-3zM4 17h3v3H4zm13 0h3v3h-3z'
                : 'M10 2H7v2H5v2H3v3H2v6h2v3h2v2h3v2h7v-2h3v-2h2v-3h1v-2h-3v1h-5v-1h-3v-2H9V5h1Z'
            "
          />
        </svg>
      </button>
    </div>

    <article>
      <div class="hey">&gt; Hey, I'm</div>
      <h1>Mishanya</h1>
      <div class="role">DevOps Engineer <b>&amp;</b> Backend Developer</div>
      <div class="buttons">
        <a href="https://github.com/misshanya"
          ><svg><use href="#git" /></svg>GitHub</a
        ><a href="https://t.me/misshanya7"
          ><svg viewBox="0 0 24 24">
            <path
              d="M22 3Q23 3 22.8 5L19.6 21Q19.3 23 17 21.5L10 16Q9 15 10 14L18 7Q18.4 6.4 17.5 6.9L7 13.6 2 12Q0 11.3 2 10.5Z"
            /></svg
          >Telegram</a
        >
      </div>
    </article>
  </div>
</template>
