<template>
    <div class="cards" >
        <div class="card" v-for="ticket in tickets" :key="ticket.id" style="width: 500px; margin: 10px;">
            <!-- {{ ticket.id}} -->
            <img :src="ticket.image" :alt="ticket.name" class="card-image" />

            <div class="card-body">
                <h5 class="card-title">{{ticket.name }}</h5>
                <p class="card-text">{{ ticket.price }}</p>
                <p class="card-text">{{ ticket.description }}</p>
                <p class="card-text">{{ ticket.benefits }}</p>
                <button :class="['btn', ticket.favourite? 'btn-success' : 'btn-danger']" @click="toggleFavourite(ticket.id)">{{ ticket.favourite ? 'favourite Added' : 'Add favourite'}}</button>
           
            </div> 
        </div>  
    </div>
</template>
 <style> 
/* Layout container */
.cards {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  padding: 25px;
  justify-content: center;
  background: #f2f2f2; /* neutral background */
}

/* Card wrapper */
.card {
  width: 360px;
  background: #ffffff;
  border-radius: 10px;
  border: 1px solid #ddd;
  overflow: hidden;
  box-shadow: 0 3px 8px rgba(0, 0, 0, 0.08);
  transition: 0.3s ease;
}

.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 6px 16px rgba(0, 0, 0, 0.12);
}

/* Image */
.card-image {
  width: 100%;
  height: 180px;
  object-fit: cover;
}

/* Card content */
.card-body {
  padding: 15px 18px;
}

.card-title {
  font-size: 1.4rem;
  color: #222;
  margin-bottom: 8px;
}

.card-price {
  font-size: 1.1rem;
  color: #444;
  font-weight: 600;
  margin-bottom: 12px;
}

.card-description,
.card-benefits {
  font-size: 0.95rem;
  color: #555;
  margin-bottom: 10px;
}

.card-benefits {
  font-style: italic;
}

/* Buttons */
.btn {
  width: 100%;
  padding: 10px;
  border-radius: 6px;
  border: none;
  font-size: 1rem;
  transition: 0.2s ease;
  cursor: pointer;
}

/* Neutral button */
.btn-default {
  background: #dcdcdc;
  color: #333;
}

.btn-default:hover {
  background: #c8c8c8;
}

/* When selected */
.btn-active {
  background: #4f4f4f;
  color: white;
}

.btn-active:hover {
  background: #3d3d3d;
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
                        const ticketFavourite = this.tickets.find(ticket => ticket.id === ticketID)
                        if (ticketFavourite) {
                            ticketFavourite.favourite = !ticketFavourite.favourite
        
            }
    
        }
    }
  }

</script>