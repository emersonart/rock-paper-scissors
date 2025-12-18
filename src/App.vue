<script setup lang="ts">
import ProgressBar from './components/ProgressBar.vue'
import { ref, computed, onMounted } from 'vue'
import RockIcon from './components/icons/RockIcon.vue'
import PaperIcon from './components/icons/PaperIcon.vue'
import ScissorsIcon from './components/icons/ScissorsIcon.vue'
const wins = ref<number>(0)
const losses = ref<number>(0)
const draws = ref<number>(0)

const choice = ref<string | null>(null)
const computerChoice = ref<('rock' | 'paper' | 'scissors') | null>(null)
const verdict = ref<string | null>('')

const outcomes: null | undefined | Record<string, Record<string, string>> = {
	rock: {
		rock: 'draw',
		paper: 'loss',
		scissors: 'win',
	},
	paper: {
		rock: 'win',
		paper: 'draw',
		scissors: 'loss',
	},
	scissors: {
		rock: 'loss',
		paper: 'win',
		scissors: 'draw',
	}
}

const play = (c: string) => {
	choice.value = c

	const choices: string[] = ['rock', 'paper', 'scissors']
	const random: number = Math.floor(Math.random() * choices.length)

	computerChoice.value = choices[random] as 'rock' | 'paper' | 'scissors'

	const outcome: string | undefined = outcomes?.[c]?.[computerChoice.value]

	if (outcome === 'win') {
		wins.value++
		verdict.value = 'You win!'
	} else if (outcome === 'loss') {
		losses.value++
		verdict.value = 'You lose!'
	} else {
		draws.value++
		verdict.value = 'It\'s a draw!'
	}
	SaveGame()
}
const SaveGame = () => {
	localStorage.setItem('wins', wins.value.toString())
	localStorage.setItem('losses', losses.value.toString())
	localStorage.setItem('draws', draws.value.toString())
}

const LoadGame = () => {
	wins.value = parseInt(localStorage.getItem('wins') || '0')
	losses.value = parseInt(localStorage.getItem('losses') || '0')
	draws.value = parseInt(localStorage.getItem('draws') || '0')
}

const winPercentage = computed<number>(() => {
	const total = wins.value + losses.value + draws.value;
	return total > 0 ? wins.value / total * 100 : 0
})

const ResetRound = (): void => {
	choice.value = null
	computerChoice.value = null
	verdict.value = ''
}

const ResetAll = (): void => {
	wins.value = 0
	losses.value = 0
	draws.value = 0
	ResetRound()
	SaveGame()
}

onMounted(() => {
	LoadGame()
	window.addEventListener('keydown', (e: KeyboardEvent) => {
		if (e.key === 'r') {
			ResetRound()
		}
		if (choice.value === null || choice.value === '') {
			if (e.key == '1') {
				play('rock')
			}
			if (e.key == '2') {
				play('paper')
			}
			if (e.key == '3') {
				play('scissors')
			}
		}

	})
})
</script>

<template>
	<div class="bg-gray-700 text-white text-center min-h-screen flex flex-col">
		<header class="container mx-auto p-6">
			<h1 class="text-4xl font-bold">Rock Paper Scissors</h1>

		</header>
		<main class="container mx-auto p-6 flex-1 flex flex-col items-center justify-center">
			<div v-if="choice === null || choice === ''" class="flex items-center justify-center flex-wrap gap-4 px-4">
				<button @click="play('rock')" class="bg-white rounded-full shadow-lg w-24 h-24 sm:w-32 sm:h-32 md:w-40 md:h-40 lg:w-48 lg:h-48 p-4 sm:p-6 md:p-8 lg:p-12
					transition-colors duration-300 hover:bg-purple-600 justify-center items-center flex cursor-pointer">
					<RockIcon class="w-8 h-8 sm:w-10 sm:h-10 md:w-12 md:h-12 lg:w-16 lg:h-16" />
				</button>
				<button @click="play('paper')" class="bg-white rounded-full shadow-lg w-24 h-24 sm:w-32 sm:h-32 md:w-40 md:h-40 lg:w-48 lg:h-48 p-4 sm:p-6 md:p-8 lg:p-12
					transition-colors duration-300 hover:bg-cyan-600 justify-center items-center flex cursor-pointer">
					<PaperIcon class="w-8 h-8 sm:w-10 sm:h-10 md:w-12 md:h-12 lg:w-16 lg:h-16" />
				</button>
				<button @click="play('scissors')" class="bg-white rounded-full shadow-lg w-24 h-24 sm:w-32 sm:h-32 md:w-40 md:h-40 lg:w-48 lg:h-48 p-4 sm:p-6 md:p-8 lg:p-12
					transition-colors duration-300 hover:bg-amber-600 justify-center items-center flex cursor-pointer">
					<ScissorsIcon class="w-8 h-8 sm:w-10 sm:h-10 md:w-12 md:h-12 lg:w-16 lg:h-16" />
				</button>
			</div>
			<div v-else>
				<div class="text-3xl mb-4">
					You picked <span class="text-pink-500">{{ choice }}</span>
				</div>
				<div class="text-3xl mb-4">
					The computed picked <span class="text-green-500">{{ computerChoice }}</span>
				</div>
				<div class="text-6xl mb-12">
					{{ verdict }}
				</div>
				<button @click="ResetRound()" class="bg-white text-gray-800 font-bold py-4 px-8 rounded-full
					shadow-lg transition-colors duration-300 hover:bg-gray-300">
					Play Again
				</button>
			</div>

			<div class="mt-12 text-3xl mb-4">
				{{ wins }} Wins | {{ losses }} Losses | {{ draws }} Draws
			</div>

			<div class="text-lg">
				Win rate: {{ winPercentage.toFixed(2) }}%
				<ProgressBar :percent="winPercentage" />


			</div>

			<div class="mt-16">
				<button class="bg-white text-gray-800 font-bold py-2 px-4 rounded-full align-baseline
					shadow-lg transition-colors duration-300 hover:bg-gray-300" @click="ResetAll()">Start over</button>
			</div>
		</main>
	</div>
</template>
