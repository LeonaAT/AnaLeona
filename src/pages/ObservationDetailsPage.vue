<template>
  <q-page class="q-pa-md bg-grey-2">
    <p>ID opažanja: {{ route.params.id }}</p>
    <q-card class="q-pa-md shadow-2">
      <h1 class="text-h5 text-primary">
        Detalji opažanja
      </h1>

      <p>Ovdje možete pregledati detalje odabranog opažanja.</p>
      <p>Sve informacije o opažanju nalaze se na jednom mjestu.</p>

      <q-separator class="q-my-md" />

      <q-list>
        <q-item>
          <q-item-section>
            <q-item-label>Datum opažanja</q-item-label>
            <q-item-label caption>23.11.2026.</q-item-label>
          </q-item-section>
        </q-item>

        <q-item>
          <q-item-section>
            <q-item-label>Opis opažanja</q-item-label>
            <q-item-label caption>
              Ovdje će biti prikazan opis.
            </q-item-label>
          </q-item-section>
        </q-item>
      </q-list>
    </q-card>
  </q-page>
</template>

<script setup>
import { useRoute } from 'vue-router';
const route = useRoute();
</script>

