<template>

  <MenuHeader />
  <TempuraBody />

</template>

<script>

import MenuHeader from '../molecules/MenuHeader.vue'
import TempuraBody from '../molecules/TempuraBody.vue'


export default {
  name: 'TempuraView',
  components: {
    MenuHeader,
    TempuraBody,
  }
}
</script>
