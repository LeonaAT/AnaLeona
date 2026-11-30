<template>
  <q-page class="q-pa-md bg-grey-2">
    <q-card class="q-pa-md shadow-2">
      <h1 class="text-h5 text-primary">
        Senzori
      </h1>

      <p>Ovdje možete pregledati podatke senzora.</p>
      <p>Pratite stanje i informacije prikupljene senzorima.</p>

      <q-separator class="q-my-md" />

      <q-list bordered separator>
        <q-item>
          <q-item-section avatar>
            <q-icon name="sensors" color="primary" />
          </q-item-section>

          <q-item-section>
            <q-item-label>Senzor 1</q-item-label>
            <q-item-label caption>
              Status: Aktivan
            </q-item-label>
          </q-item-section>
        </q-item>
      </q-list>
    </q-card>
  </q-page>
</template>


<script setup>
//
</script>
