<template>
  <MenuHeader />
  <SpicyBowlsBody />
</template>

<script>
import MenuHeader from '../molecules/MenuHeader.vue'
import SpicyBowlsBody from '../molecules/SpicyBowlsBody.vue'


export default {
  name: 'SpicyBowlsView',
  components: {
    MenuHeader,
    SpicyBowlsBody,
  }
}
</script>
