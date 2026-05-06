<script setup>
import VAchievements from '@/components/VAchievements.vue';
import VClients from '@/components/VClients.vue';
import VCta from '@/components/VCta.vue';
import VCustomer from '@/components/VCustomer.vue';
import VPromo from '@/components/VPromo.vue';
import VUnlock from '@/components/VUnlock.vue';
import VManage from '@/components/VManage.vue';
</script>

<template>
  <main>
    <VPromo />
    <VClients />
    <VManage />
    <VUnlock />
    <VAchievements />
    <VCustomer />
    <VCta />
  </main>
</template>
