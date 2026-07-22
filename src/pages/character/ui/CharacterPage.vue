<script setup lang="ts">
import { ref, watch } from "vue";
import AutoClicker from "./AutoClicker.vue";

interface CharacterLocation {
  name: string;
  url: string;
}

interface CharacterOrigin {
  name: string;
  url: string;
}

interface Character {
  created: string;
  episode: string[];
  gender: string;
  id: number;
  image: string;
  location: CharacterLocation;
  name: string;
  origin: CharacterOrigin;
  species: string;
  status: string;
  type: string;
  url: string;
}

const characterId = ref(1);
const isLoading = ref(false);
const character = ref<Character | null>(
  await getCharacterById(characterId.value),
);

async function getCharacterById(id: number): Promise<Character | null> {
  isLoading.value = true;

  try {
    const res = await fetch(`https://rickandmortyapi.com/api/character/${id}`);
    const data = (await res.json()) as Character;
    return data;
  } catch (e) {
    console.error(e);
    return null;
  } finally {
    isLoading.value = false;
  }
}

watch(characterId, async (newValue) => {
  character.value = await getCharacterById(newValue);
});

function setPrevCharacter() {
  characterId.value = characterId.value - 1;
}

function setNextCharacter() {
  characterId.value = characterId.value + 1;
}

function setDefaultId() {
  characterId.value = 1;
}
</script>

<template>
  <section>
    <nav class="navigation">
      <button
        :disabled="characterId === 1 || isLoading === true"
        @click="setPrevCharacter"
      >
        Previous Character
      </button>
      <button :disabled="isLoading === true" @click="setNextCharacter">
        next Character
      </button>
      <button @click="setDefaultId">Default id</button>
    </nav>
    <AutoClicker @tick="setNextCharacter" />
    <div class="output">
      <div class="loading_text">Loading: {{ isLoading }}</div>
      Result:
      <div class="result">{{ character }}</div>
    </div>
  </section>
</template>

<style scoped>
.navigation {
  background-color: rgb(152, 147, 139);
  border: 5px solid rgb(26, 25, 25);
  padding: 20px;
  display: flex;
  justify-content: space-evenly;
  align-items: center;
  gap: 12px;
  border-radius: 20px;
  border: 5px;
}

button {
  width: 25vw;
  background-color: #b8b4b4;
  border-radius: 20px;
  height: 5vh;
  color: rgb(22, 22, 22);
}

.output {
  background-color: #d7b7b7;
  border: 3px solid rgb(26, 25, 25);
  border-radius: 20px;
  padding: 20px;
}

.loading_text {
  margin-bottom: 5px;
}

.result {
  border: 2px solid rgb(26, 25, 25);
  border-radius: 20px;
  padding: 10px;
  margin-top: 10px;
  background-color: #eac8c8;
}
</style>
