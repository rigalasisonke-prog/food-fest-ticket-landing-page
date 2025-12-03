<template>
    <div class="cards" >
        <div class="card" v-for="ticket in tickets" style="width: 500px; margin: 10px;">
            <!-- {{ ticket.id}} -->
            <img :src="ticket.image" :alt="ticket.name" class="card-image" />

            <div class="card-body">
                <h5 class="card-title">{{ticket.name }}</h5>
                <p class="card-text">{{ ticket.price }}</p>
                <p class="card-text">{{ ticket.description }}</p>
                <p class="card-text">{{ ticket.benefits }}</p>

                <!-- <ul class="benefits">
                 <li v-for="(benefit, index) in ticket.benefits" :key="index">
                    {{ benefit }}
                  </li>
               </ul> -->
            </div> 
        </div>  
    </div>
</template>
 <style>
  .cards{
    display: flex;
  }
</style>
<script>
    export default{
        data(){
            return{
                // fruits: ["banana", "guava"]
                tickets: [
  { 
    id: 1,
    name: "Gold",
    price: 1000,
    description:
      "Enjoy priority access, exclusive tasting menus, VIP seating areas, and special perks that turn your day at the festival into a luxury dining adventure. Perfect for guests who want to explore the full flavor of the fest without the lines, limits, or crowds.",
    benefits:
      "Take home a premium tote with festival-exclusive goodies (stickers, coupons, samples, or branded gifts).",
    image:
      "https://media.istockphoto.com/id/2024736512/vector/isolated-golden-cover-template.jpg?s=612x612&w=0&k=20&c=3reRiIeVY1tiGr1Dv_rPqaVeqtp-h_NvzlMaOwq160I=",
    favourite: false  
  },

  {
    id: 2,
    name: "Silver",
    price: 800,
    description:
      "Enjoy one discounted festival beverage—beer, cocktail, soda, or specialty drink.",
    benefits:
      "Ideal for foodies who want more convenience, more perks, and more bites—at a friendly price.",
    image:
      "https://media.istockphoto.com/id/1438460071/vector/silver-ticket-vector-illustration.jpg?s=612x612&w=0&k=20&c=agqZ7EIk_BnqIUJKzVVC3EbOZqRdOX0AaB8WZdZGsiI=",
    favourite:false
  },

  {
    id: 3,
    name: "Bronze",
    price: 500,
    description:
      "Simple, flexible, and great for groups or first-time visitors.",
    benefits:
      "Catch cooking demos, music acts, competitions, and more.",
    image:
      "https://media.istockphoto.com/id/1367467344/vector/vintage-retro-tickets-classic-vintage-retro-ticket-for-movies-theatre-circus-parties-cinema.jpg?s=612x612&w=0&k=20&c=QU6Teywz6Rq2jtzlrcpShrobRo6QBH4seu8r-8IZNNM=",
    favourite:false
  }
]
            }
        },
        methods:{
            toggleFavourite(ticketID){
                        const ticketFavourite = this.ticket(ticket => ticket.id === tickeyID)
                        if (ticketFavourite) {
                            ticketFavourite = !ticketFavourte
        
            }
    
        }
    }}

</script>