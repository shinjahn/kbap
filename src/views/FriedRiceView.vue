<template>

  <MenuHeader />
  <FriedRiceBody />

</template>

<script>
import MenuHeader from '../molecules/MenuHeader.vue'
import FriedRiceBody from '../molecules/FriedRiceBody.vue'


export default {
  name: 'FriedRiceView',
  components: {
    MenuHeader,
    FriedRiceBody,
  }
}
</script>
