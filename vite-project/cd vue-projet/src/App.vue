
<template>
 
    <Navbar/>
   <div class="w-full min-h-screen bg-gray-50 dark:bg-gray-900 font-sans transition-colors">

    <!-- Outer fixed-width container -->
    <div class="max-w-1080px mx-auto grid grid-rows-[auto] gap-2">

  
      <nav class="flex justify-between items-center py-4 px-6 bg-gray-200 dark:bg-gray-800 shadow-md rounded">
        <h1 class="text-xl font-bold text-gray-800 dark:text-gray-100">Portfolio</h1>
        <div class="flex items-center gap-4">
          <button 
            @click="toggleDarkMode"
            class="px-3 py-1 bg-gray-300 dark:bg-gray-700 text-gray-800 dark:text-gray-200 rounded hover:bg-gray-400 hover:dark:bg-gray-600 transition-colors"
          >
            
          </button>
        </div>
      </nav>

  
      <section class="grid grid-cols-12 gap-4 h-400px">

      <div class="col-span-12 md:col-span-6 flex flex-col justify-center p-4 md:p-6">
  <div class="relative p-0 rounded-lg shadow-2xl overflow-hidden border border-gray-200 
              min-h-100 h-auto transition-all duration-700 ease-in-out
              bg-[#fcfaf7] hover:bg-purple-50 group animate-bg-change hover:animate-none">
    
    <div class="absolute left-8 md:left-12 top-0 bottom-0 w-px bg-red-300 z-20"></div>

    <div class="absolute inset-0 z-0 pointer-events-none" 
         style="background-image: linear-gradient(to bottom, transparent 35px, #e2e8f0 35px, #e2e8f0 36px); 
                background-size: 100% 36px; 
                background-position: 0 16px;">
    </div>

    <div class="relative z-10 p-10 md:p-14 pt-8 ml-4 md:ml-6">
      
      <h2 class="inline-block border-r-4 border-gray-800 
                 text-xl md:text-3xl font-mono font-bold text-gray-800 mb-9 
                 animate-typing leading-tight">
        Hello, I'm Virág
      </h2>

      <div class="font-mono text-gray-700 text-sm md:text-lg leading-9 antialiased">
        <p class="animate-fadeIn mb-9" style="animation-delay: 0.5s; animation-fill-mode: forwards;">
          I'm a creative, hardworking, artistic and practical person.
        </p>
        <p class="animate-fadeIn mb-9" style="animation-delay: 1s; animation-fill-mode: forwards;">
          I'm a second semester Multimediadesign student at the Syddansk Erhvervsakadami (SEA) in Esbjerg.
        </p>
        <p class="animate-fadeIn" style="animation-delay: 1.5s; animation-fill-mode: forwards;">
          Here you can see my works I created so far. I hope you like it!
        </p>
      </div>
    </div>

    <div class="absolute inset-0 opacity-0 group-hover:opacity-100 transition-opacity duration-1000 pointer-events-none
                bg-linear-to-tr from-purple-500/5 to-transparent"></div>
  </div>
</div>


      
        <div class="col-span-12 md:col-span-6 h-full flex items-center justify-center p-6">
          <img src="c:\Users\Anita\Downloads\IMG-20260420-WA0009 (2).jpg" class="w-full max-w-300px h-auto object-cover rounded shadow-lg"/>
        </div>
      </section>

      <section class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
        <BaseCard
          v-for="i in 8"
          :key="i"
          :title="`Portfolio ${i}`"
          :description="'Check my portfolio'"
          :img="`https://picsum.photos/300/200?random=${i}`"
        />
      </section>

      <section class="portfolio max-w-7xl mx-auto px-4 py-0">
    <h2 class="inline-block px-6 py-3 rounded-2xl text-3xl font-bold
               /* Háttér színe és elmosódása */
               bg-purple-300 dark:bg-purple-500 text-white
               /* Látványos árnyék (színes árnyékkal) */
               shadow-[0_10px_20px_-5px_rgba(37,99,235,0.4)] 
               dark:shadow-[0_10px_20px_-5px_rgba(59,130,246,0.5)]
               /* Opcionális: egy kis dőlés vagy animáció */
               hover:scale-105 transition-transform duration-300">
                <a :href="cvPdfUrl" download="Trexler-Virag-CV.pdf">
                  My CV
                </a>
              </h2>

    <div class="grid grid-cols-2 gap-6 mb-1">
  
    <div class="rounded-xl shadow-xl bg-white p-6">
      <img src="c:\Users\Anita\Downloads\CVFIle_page-0001.jpg" class="w-full rounded mb-4">
    </div>
     
    <div class="relative rounded-xl shadow-2xl hover:scale-105 transition transform duration-300 w-full h-80 bg-purple-80 dark:bg-purple-800 flex flex-col justify-center items-center">
      <span class="font-bold text-gray-800 dark:text-white mb-4">Watch my CV Video</span>
      <a href="https://youtu.be/I9TLpMDBr4s?si=1W7tNAPdbb65s83j" target="_blank" class="bg-purple-300 text-white px-4 py-2 rounded hover:bg-purple-600 transition">
        Click here!
      </a>
    </div>

    </div>

    

    <div class="h-4"></div>

    <!-- Munkák: dobókocka / szabad flow -->
  
      </section>

      <section class="portfolio max-w-7xl mx-auto px-4 py-0">
    <h2 class="inline-block px-6 py-3 rounded-2xl text-3xl font-bold
               /* Háttér színe és elmosódása */
               bg-purple-300 dark:bg-purple-500 text-white
               /* Látványos árnyék (színes árnyékkal) */
               shadow-[0_10px_20px_-5px_rgba(37,99,235,0.4)] 
               dark:shadow-[0_10px_20px_-5px_rgba(59,130,246,0.5)]
               /* Opcionális: egy kis dőlés vagy animáció */
               hover:scale-105 transition-transform duration-300">
                <a href="#works">
                  Works
                </a>
              </h2>

    <div class="grid grid-cols-4 gap-6 mt-6">
      <div 
        class="relative rounded-xl shadow-2xl hover:scale-105 transition transform duration-300 w-full h-64 cursor-pointer"
        @click="openWork(works[0])"
      >
        <img src="c:\Users\Anita\Downloads\EASV INT DAY Poster_page-0001hhhhhh.jpg" alt="Poster" class="w-full h-full object-cover rounded-xl"/>
        <div class="absolute bottom-0 w-full p-4 bg-linear-to-t from-black/70 to-transparent text-center">
          <span class="text-white font-bold">Poster</span>
        </div>
      </div>

      <div 
        class="relative rounded-xl shadow-2xl hover:scale-105 transition transform duration-300 w-full h-64 cursor-pointer"
        @click="openWork(works[1])"
      >
        <img src="c:\Users\Anita\Downloads\Mini-me Tre.Vri_page-0001.jpg" alt="Mini me" class="w-full h-full object-cover rounded-xl"/>
        <div class="absolute bottom-0 w-full p-4 bg-linear-to-t from-black/70 to-transparent text-center">
          <span class="text-white font-bold">Mini me</span>
        </div>
      </div>

      <div 
        class="relative rounded-xl shadow-2xl hover:scale-105 transition transform duration-300 w-full h-64 cursor-pointer"
        @click="openWork(works[2])"
      >
        <img src="c:\Users\Anita\Downloads\julia roberts [helyreállított]_page-0001.jpg" alt="Illustration" class="w-full h-full object-cover rounded-xl"/>
        <div class="absolute bottom-0 w-full p-4 bg-linear-to-t from-black/70 to-transparent text-center">
          <span class="text-white font-bold">Illustration</span>
        </div>
      </div>

      <div 
        class="relative rounded-xl shadow-2xl hover:scale-105 transition transform duration-300 w-full h-64 cursor-pointer"
        @click="openWork(works[3])"
      >
       <iframe 
       src="https://www.youtube.com/embed/k7pCgxGzH7s?autoplay=1&mute=1&loop=1&playlist=k7pCgxGzH7s" 
       class="w-full h-full object-cover rounded-xl"
       frameborder="0" 
        allow="autoplay; encrypted-media" 
        allowfullscreen>
        </iframe>
        <div class="absolute bottom-0 w-full p-4 bg-linear-to-t from-black/70 to-transparent text-center">
          <span class="text-white font-bold">Conceptual Visual Design (Audio and Artwork)</span>
          
        </div>
      </div>

      <div 
        class="relative rounded-xl shadow-2xl hover:scale-105 transition transform duration-300 w-full h-64 cursor-pointer"
        @click="openWork(works[4])"
      >
        <img src="c:\Users\Anita\Downloads\mushroom. (1).jpg" alt="Photography" class="w-full h-full object-cover rounded-xl"/>
        <div class="absolute bottom-0 w-full p-4 bg-linear-to-t from-black/70 to-transparent text-center">
          <span class="text-white font-bold">3D Work</span>
        </div>
      </div>
    </div>
<div class="mt-16 p-8 bg-gray-100 rounded-3xl backdrop-blur-sm border border-white-100 shadow-2xl">
  <h2 class="text-3xl font-extrabold bg-purple-300 border border-purple-300 rounded-2xl text-gray-50 mb-8 text-center tracking-tight">Project Details</h2>
  
  <div class="grid grid-cols-1 md:grid-cols-2 gap-12">
    
    <div class="space-y-8">
      <div class="group border-l-4 border-purple-300 pl-6 py-2 hover:bg-gray-800/30 transition duration-300">
        <h3 class="text-xl font-bold text-purple-400 uppercase tracking-wider mb-2">1. Poster</h3>
        <p class="text-gray-500 leading-relaxed">
         I created this poster for the SEA's (Syddansk Erhversakademi) International Day for adverstising the event.
          The design focuses on vibrant colors and dynamic typography to capture attention and convey the excitement of the event.
          I made it with Adobe Illustrator and Photoshop.
        </p>
      </div>

      <div class="group border-l-4 border-purple-300 pl-6 py-2 hover:bg-gray-800/30 transition duration-300">
        <h3 class="text-xl font-bold text-purple-400 uppercase tracking-wider mb-2">2. Mini me</h3>
        <p class="text-gray-500 leading-relaxed">
          My mini me is inspired by cubistic vector art and the idea of self-reflection.
          I created it with Adobe Illustrator.
        </p>
      </div>

      <div class="group border-l-4 border-purple-300 pl-6 py-2 hover:bg-gray-800/30 transition duration-300">
        <h3 class="text-xl font-bold text-purple-400 uppercase tracking-wider mb-2">3. Illustration</h3>
        <p class="text-gray-500 leading-relaxed">
          This illustration is a digital portrait of Julia Roberts, 
          created by using different geometric colorful shapes.
        </p>
      </div>
    </div>

    <div class="space-y-8">
      <div class="group border-l-4 border-purple-300 pl-6 py-2 hover:bg-gray-800/30 transition duration-300">
        <h3 class="text-xl font-bold text-purple-400 uppercase tracking-wider mb-2">4. Conceptual Design</h3>
        <p class="text-gray-500 leading-relaxed">
         I created a cover of a song called "What could have been"from Arcane.I made cover not just of teh music
         but I made for it an album cover as well(eventough it's not an album). 
         At the album's cover I putted one of the main charcters face that I made in Illustrator
         with the same techinique as the Julia Roberts illustration. I wanted to create a visual identity for the song.

        </p>
      </div>

      <div class="group border-l-4 border-purple-300 pl-6 py-2 hover:bg-gray-800/30 transition duration-300">
        <h3 class="text-xl font-bold text-purple-400 uppercase tracking-wider mb-2">5. 3D Works</h3>
        <p class="text-gray-500 leading-relaxed">
         I created this work with Blender,it's showing a human like mushroom figure with mushroom houses
         surronded in fantasy world. I wanted to create a dreamy and surreal atmosphere with this work. 
        </p>
      </div>
    </div>

  </div>
</div>
    

    <div class="h-4"></div>

    <!-- Munkák: dobókocka / szabad flow -->
  
      </section>

      <!-- FOOTER -->
      <footer class="mt-12 py-8 px-6 bg-gray-100 dark:bg-gray-800 rounded-lg shadow-md">
        <div class="max-w-7xl mx-auto flex flex-col items-center justify-center gap-6">
          <!-- Footer Text -->
          <div class="text-center">
            <p class="text-gray-700 dark:text-gray-300 font-semibold mb-2">
              © 2026 Virág Trexler. All rights reserved.
            </p>
            <p class="text-gray-600 dark:text-gray-400 text-sm">
              Creative Multimedia Designer Student @ SEA Esbjerg
            </p>
          </div>

          <!-- Social Links -->
          <div class="flex items-center gap-6">
            <a 
              :href="linkedinUrl" 
              target="_blank" 
              rel="noopener noreferrer"
              class="flex items-center gap-2 px-4 py-2 bg-purple-300 hover:bg-purple-300 text-white rounded-lg transition-colors duration-300 font-semibold"
            >
              <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                <path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433c-1.144 0-2.063-.926-2.063-2.065 0-1.138.92-2.063 2.063-2.063 1.14 0 2.064.925 2.064 2.063 0 1.139-.925 2.065-2.064 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.225 0z"/>
              </svg>
              Connect on LinkedIn
            </a>
          </div>

          <!-- Contact Info -->
          <div class="text-center text-sm text-gray-600 dark:text-gray-400">
            <p>Feel free to reach out for collaborations or inquiries!</p>
          </div>
        </div>
      </footer>

    </div>
  </div>

  <!-- Modal/Lightbox -->
  <div 
    v-if="selectedWork"
    class="fixed inset-0 z-50 bg-black/80 flex items-center justify-center p-4"
    @click="closeWork"
  >
    <div class="bg-white dark:bg-gray-800 rounded-xl shadow-2xl max-w-4xl w-full" @click.stop>
      <div class="flex justify-between items-center p-6 border-b border-gray-200 dark:border-gray-700">
        <h3 class="text-2xl font-bold text-gray-800 dark:text-white">{{ selectedWork.title }}</h3>
        <button 
          @click="closeWork"
          class="text-gray-500 hover:text-gray-700 dark:text-gray-400 dark:hover:text-gray-200 text-3xl"
        >
          ×
        </button>
      </div>
      <div class="p-6 flex justify-center">
        <img v-if="selectedWork.img" :src="selectedWork.img" :alt="selectedWork.title" class="max-w-2xl max-h-96 h-auto rounded-lg"/>
        <p v-else class="text-center text-gray-500 dark:text-gray-400">Kép még nincs feltöltve</p>
      </div>
    </div>
  </div>

</template>

<script setup>
import { ref } from 'vue';
import NavBar from './components/NavBar.vue';
//import cvPdfUrl from './assets/Trexler-Virag.pdf';

const cvPdfUrl = new URL('./assets/Trexler-Virag-CV.pdf', import.meta.url).href;
const linkedinUrl = 'https://www.linkedin.com/in/virág-trexler-a35a3b331';

const selectedWork = ref(null);

// Importáld az assets mappából ha le tudod tölteni oda a képet
// import posterImg from './assets/poster.jpg';

const works = [
  { 
    title: 'Poster', 
    img: new URL('./assets/poster.jpg', import.meta.url).href,
  },
  { 
    title: 'Mini me', 
    img: new URL('./assets/Mini-me Tre.Vri_page-0001.jpg', import.meta.url).href 
  },
  { title: 'Illustration', img: new URL('./assets/julia roberts [helyreállított]_page-0001.jpg', import.meta.url).href },
  { 
  title: 'Music/Music cover', 
  video: new URL('./https://youtu.be/k7pCgxGzH7s?si=fsBCYHiLkzza6nlB', import.meta.url).href},
  { title: '3D work',img: new URL('./assets/mushroom. (1).jpg',import.meta.url).href,}
  
];


const openWork = (work) => {
  selectedWork.value = work;
};

const closeWork = (work) => {
  selectedWork.value = null;
};




</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Open+Sans:wght@400;600;700&display=swap');

html {
  font-family: 'Open Sans', sans-serif;
}
</style>
