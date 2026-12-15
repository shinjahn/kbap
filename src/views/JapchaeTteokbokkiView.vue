<template>
  <MenuHeader />
  <JapchaeTteokbokkiBody />
</template>

<script>
import MenuHeader from '../molecules/MenuHeader.vue'
import JapchaeTteokbokkiBody from '../molecules/JapchaeTteokbokkiBody.vue'


export default {
  name: 'JapchaeTteokbokkiView',
  components: {
    MenuHeader,
    JapchaeTteokbokkiBody,
  }
}
</script>
