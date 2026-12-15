<template>
  <MenuHeader />
  <KoreanPancakeBody />
</template>

<script>
import MenuHeader from '../molecules/MenuHeader.vue'
import KoreanPancakeBody from '../molecules/KoreanPancakeBody.vue'


export default {
  name: 'KoreanPancakeView',
  components: {
    MenuHeader,
    KoreanPancakeBody,
  }
}
</script>
