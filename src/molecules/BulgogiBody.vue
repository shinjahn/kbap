<template>

  <div class="menu-title">
    <p>Bulgogi Dish</p>
  </div>


  <div class="bulgogi-container-1">

    <div class="Bulgogi-grid-1">
      <div>
        <img class="menu-pic" src="../assets/BulgogiBeef.jpg">
      </div>
      <div class="menu-text">
        <p>Beef Bulgogi</p>
        <!-- <p>14.99</p> -->
      </div>
    </div>

    <div class="Bulgogi-grid-2">
      <div>
        <img class="menu-pic" src="../assets/BulgogiChicken.jpg">
      </div>
      <div class="menu-text">
        <p>Chicken Bulgogi</p>
        <!-- <p>12.99</p> -->
      </div>
    </div>

    <div class="Bulgogi-grid-3">
      <div>
        <img class="menu-pic" src="../assets/BulgogiPork.jpg">
      </div>
      <div class="menu-text">
        <p>Pork Bulgogi</p>
        <!-- <p>12.99</p> -->
      </div>
    </div>

  </div>


  <div class="bulgogi-container-2">

    <div class="Bulgogi-grid-4">
      <div>
        <img class="menu-pic" src="../assets/ShrimpBowl.jpg">
      </div>
      <div class="menu-text">
        <p>Shrimp Bowl</p>
        <!-- <p>14.99</p> -->
      </div>
    </div>
   
  </div>


</template>


<script>

  export default {
    name: 'BulgogiBody'
  }

</script>



<style scoped>

/* for desktop */
@media (min-width:701px) {

  .menu-title {
    text-align: center;
    font-size: 3vw;
    font-weight: bold;
    line-height: 0.5vw;
    margin-bottom: 5vw;
    color: darkblue;
  }


  .bulgogi-container-1, .bulgogi-container-2 {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    width: 100%;
    height: 28vw;
    margin-top: 0.5vw;
    background-color: rgb(250,250,250);
  }    
  
  .menu-pic {
    width: 22vw;
    height: 18vw;
    margin-top: 1vw;
    margin-left: 1.5vw;
  }

  .menu-text {
    text-align: center;
    color: darkblue;
    font-style: optima;
    font-size: 2vw;
    font-weight: bold;
    line-height: 0.5vw;
    margin-top: -0.5vw;
  }

}


/* for Phone */
@media (max-width:700px) {

  .menu-title {
    text-align: center;
    font-size: 1.5rem;
    font-weight: bold;
    line-height: 1rem;
    margin-top: 10vw;
    color: darkblue;
  }

  .menu-pic {
    width: 15rem;
    height: auto;
    margin-top: 4vw
  }
  
  .menu-text {
    text-align: center;
    color: darkblue;
    font-style: optima;
    font-size: 1.2rem;
    font-weight: bold;
    line-height: 0.3rem;
    margin-top: -0.5vw;
  }

}
  
</style>