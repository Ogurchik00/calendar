<template>
  <div class="calendar">
		<div class="navigate">
			<img class="leftArrow arrow" src="../assets/img/arrowLeft.png" alt="back" @click="previousMonth">
			<span class="date">
				{{ monthName() }} {{ getYear() }}
			</span>
			<img class="rightArrow arrow" src="../assets/img/arrowRight.png" alt="next" @click="nextMonth">
		</div>
		<div v-for="day in weekDays" :key="day" class="weekDay">
			{{ day }}
		</div>
		<div v-for="(day, index) in daysMonth" :key="index"
			@click="day && selectDay(day)"
			class="day"
			:class="{
				empty: !day,
				selected: selectedDay && selectedDay.getDate() === day && selectedDay.getMonth() === currentDate.getMonth() && selectedDay.getFullYear() === currentDate.getFullYear(),
				today: isToday(day)
			}"
		>
			{{ day || '' }}
		</div>
	</div>
	<div class="toggleLang" @click="toggleLang">
		{{ language  }}
	</div>
</template>

<script>
	export default {

		props: {
			initDate: {
				type: String,
				default: null
			}
		},

		data() {
			const date  = this.initDate ? new Date(this.initDate) : new Date()
			return {
				currentDate: date,
				selectedDay: date,
				today: new Date(),
				language: 'ru',
			}
		},

		computed: {
			weekDays() {
				return Array.from({length: 7}, (_, index) => 
					new Date(2020, 0, index + 5).toLocaleString(this.language, {weekday: 'short'})
				)
			},
			daysMonth() {
				const year = this.currentDate.getFullYear()
				const month = this.currentDate.getMonth()
				const lastDay = new Date(year, month + 1, 0).getDate()
				const firstDayWeek = new Date(year, month, 1).getDay()
				const shift = (firstDayWeek === 0 ? 6 : firstDayWeek - 1)

				return [...Array(shift).fill(null), ...Array.from({length: lastDay}, (_, index) => index + 1)]
			}
		},

		methods: {
			previousMonth() {
				const newDate = new Date(this.currentDate)
 				newDate.setMonth(newDate.getMonth() - 1)
  			this.currentDate = newDate
			},
			monthName() {
				return this.currentDate.toLocaleString(this.language, { month: 'long' })
			},
		
			nextMonth() {
				const newDate = new Date(this.currentDate)
  			newDate.setMonth(newDate.getMonth() + 1)
 				this.currentDate = newDate
			},


			getYear() {
				return this.currentDate.getFullYear()
			},
			
			selectDay(day) {
				const newDate = new Date(this.currentDate)
				newDate.setDate(day)
				this.selectedDay = newDate
				this.currentDate = newDate
				this.$emit('dateSelected', newDate)
			},

			isToday(day) {
				if(!day) return false
				return (
					day === this.today.getDate() && this.currentDate.getMonth() === this.today.getMonth() && this.currentDate.getFullYear() === this.today.getFullYear()
				)
			},

			toggleLang() {
				this.language = this.language === 'ru' ? 'en' : 'ru'
			},

		},

	}
</script>

<style scoped>
	.calendar {
		width: 500px;
		height: 500px;
		border: 1px solid black;
		border-radius: 20px;
		display: grid;
		grid-template-columns: repeat(7, 1fr);
		grid-template-rows: repeat(7, 1fr);

	}

	.navigate{
		grid-column: 1/8;
		grid-row: 1/2;
		align-items: center;
		display: flex;
		justify-content: space-around;
	}

	.arrow {
		width: 18px;
		height: 18px;
		cursor: pointer;
	}

	.arrow:hover {
		border-radius: 20px;
		box-shadow: 0 0 4px 1px black;
	}

	.weekDay {
		display: flex;
		justify-content: center;
		align-items: center;
		font-weight: bold;
	}

	.day{
		display: flex;
		justify-content: center;
		align-items: center;
		cursor: pointer;
	}

	.day:hover {
		border: 1px solid black;
		border-radius: 50%;
	}

	.day.empty {
		cursor: default;
	}

	.today {
		border: 2px solid green;
		border-radius: 50%;
	}

	.selected {
		background-color: royalblue;
		color: white;
		border-radius: 50%;
	}

	.toggleLang {
		width: 500px;
		height: 50px;
		margin-top: 10px;
		border: 1px solid black;
		border-radius: 20px;
		display: flex;
		justify-content: center;
		align-items: center;
		cursor: pointer;
		font-size: 25px;
	}

	.toggleLang:hover {
		box-shadow: inset 0 0 10px rgba(0, 0, 0, 0.2);
	}

</style>