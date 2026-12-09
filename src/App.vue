<script setup>
import { ref, computed } from 'vue'

const people = ref([
  { name: 'Jan', age: 12 },
  { name: 'Piet', age: 20 }
])

const newName = ref('')
const newAge = ref(null)

function addPerson() {
   if (!newName.value || newAge.value === null || newAge.value === '' || newAge.value < 0) return

  people.value.push({
    name: newName.value,
    age: newAge.value
  })

  newName.value = ''
  newAge.value = null
}

const children = computed(() => {
  return people.value.filter(person => person.age < 18)
})

const adults = computed(() => {
  return people.value.filter(person => person.age >= 18)
})

const totalPeople = computed(() => {
  return people.value.length
})

const numberOfChildren = computed(() => {
  return children.value.length
})
</script>

<template>
  <div>
    <h2>Persoon toevoegen</h2>
    
    <input 
      v-model="newName" 
      type="text" 
      placeholder="Naam" 
    />
    <input 
      v-model.number="newAge" 
      type="number" 
      placeholder="Leeftijd" 
    />
    
    <button @click="addPerson">Toevoegen</button>

    <h3>Statistieken</h3>
    <p>Totaal aantal personen: {{ totalPeople }}</p>
    <p>Aantal kinderen: {{ numberOfChildren }}</p>

    <h3>Alle personen</h3>
    <ul>
      <li v-for="(person, index) in people" :key="index">
        {{ person.name }} ({{ person.age }} jaar)
      </li>
    </ul>

    <h3>Kinderen (jonger dan 18)</h3>
    <ul>
      <li v-for="(child, index) in children" :key="index">
        {{ child.name }} ({{ child.age }} jaar)
      </li>
    </ul>

    <h3>Volwassenen (18 jaar en ouder)</h3>
    <ul>
      <li v-for="(adult, index) in adults" :key="index">
        {{ adult.name }} ({{ adult.age }} jaar)
      </li>
    </ul>
  </div>
</template>
