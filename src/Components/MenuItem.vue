<script setup>
const menuItem= {
        name: 'The Clubhouse Snadwich',
        image: "/images/menu/aigars-peda-a_iKAg00LN4-unsplash.jpg",
        price: 950,
        description: 'A delicacy made of bread,beef and cheese.',
        category:'Sides'
    }

</script>

<template>
    <v-container fluid class="d-flex fill-height" align="center">
        <v-row>
            <V-col md="6">
                <v-card  class="pa-6 rounded-lg" justify="center">
                    <v-img :src="menuItem.image" cover height="500"></v-img>
                </v-card>
            </V-col>
             <V-col md="6">
                <v-card class="pa-6 rounded-lg" >
                    <v-card-title>The ClubHouse Sandwich</v-card-title>
                    <v-card-subtitle>950</v-card-subtitle>
                    <v-card-text>A delicacy made of bread,beef and cheese.</v-card-text>
                    <v-card-text>
                        <v-row>
                            <v-col md="2">Quantity</v-col>
                            <v-col md="4">
                                <v-number-input
                                control-variant="split"
                                density="compact"
                                :min="1"
                                :max="10">
                            </v-number-input>
                            </v-col>
                        </v-row>
                    </v-card-text>
                    <v-card-actions>
                        <v-btn color="teal-darken-3" variant="elevated">Order</v-btn>
                    </v-card-actions>
                </v-card>
                <v-card class="pa-6 mt-3 rounded-lg">
                <v-card-title>Reviews</v-card-title>
                <v-rating
  hover
  :length="5"
  :size="32"
  :model-value="3"
  active-color="primary"
 />
                </v-card>
            </V-col>
        </v-row>
    </v-container>
</template>


             