<template>
    <v-container>


      <!-- APP BAR -->
      <v-app-bar color="#212121" :elevation="5">
          <v-app-bar-nav-icon></v-app-bar-nav-icon>
          <v-app-bar-title color="white">PIXELCRAFT</v-app-bar-title>
        </v-app-bar>


        <!-- BODY CONTENT -->
        <v-row>
          <v-col>
            <h1>Products</h1>
            <p>Simple and comfortable plain t-shirts made for everyday style.</p>
          </v-col>
        </v-row>


        <!-- Items -->
         <v-row>
          <v-col cols="12" md="3" v-for="item in products" :key="item.id">
            <v-card elevation="5">
              <v-img
              height="200"
              src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ-WUFPH-pOFDl34XfTxJC5BamhQDGbREH41Q&s" cover
              >
            </v-img>
            <v-card-title class="text-title-medium">{{ item.name }}</v-card-title>
            <v-card-subtitle class="my-1">₱{{ item.price.toFixed(2) }}</v-card-subtitle>

            <v-card-action>
              <v-btn color="red" variant="flat" block class="mdi mdi-cart">Add to cart</v-btn>
            </v-card-action>


            </v-card>
          </v-col>
         </v-row>


        <!-- NAVIGATION DRAWER -->


    </v-container>
</template>

<script lang="ts" setup>
//@ts-nocheck
const config = useRuntimeConfig();
const products = ref([]);

//Fetch product
async function fetchProducts() {
  try{

    const response = await $fetch("/api/products", {
      baseURL: "http://localhost:1337"
    })

    products.value = response.data;
    console.log(products.value);
  
  }catch (err){
    console.error('Failed to load products');
  }
}

//Add to cart

//Submit order

//Remove  from cart
onMounted(() => {
  fetchProducts();
})

</script>

<style>

</style>