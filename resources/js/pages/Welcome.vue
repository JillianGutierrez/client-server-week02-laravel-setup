<script setup>
import { ref, onMounted } from 'vue';

// Reactive dark mode state
const isDarkMode = ref(true);

// Static current date
const currentDate = ref('August 6, 2026');

// Reactive variables for form inputs with placeholder examples
const studentName = ref('');
const studentNumber = ref('');
const course = ref('');
const section = ref('');
const subject = ref('');

// Profile picture state
const profileImage = ref(null);

// Handle profile picture upload
const handleImageUpload = (event) => {
    const file = event.target.files[0];
    if (file) {
        const reader = new FileReader();
        reader.onload = (e) => {
            profileImage.value = e.target.result;
        };
        reader.readAsDataURL(file);
    }
};

// Function to explicitly set theme mode
const setTheme = (dark) => {
    isDarkMode.value = dark;
    if (dark) {
        document.documentElement.classList.add('dark');
        localStorage.setItem('theme', 'dark');
    } else {
        document.documentElement.classList.remove('dark');
        localStorage.setItem('theme', 'light');
    }
};

// Initialize theme on mount based on local storage preference
onMounted(() => {
    const savedTheme = localStorage.getItem('theme');
    if (savedTheme === 'light') {
        setTheme(false);
    } else {
        setTheme(true);
    }
});
</script>

<template>
    <div :class="{ 'dark': isDarkMode }" class="min-h-screen transition-colors duration-500 font-sans antialiased">
        <div class="bg-gradient-to-br from-slate-100 via-zinc-100 to-gray-200 dark:from-zinc-950 dark:via-zinc-900 dark:to-black min-h-screen text-zinc-900 dark:text-zinc-100 flex items-center justify-center p-6 relative overflow-hidden">
            
            <!-- Ambient Portfolio Glow Effects -->
            <div class="absolute -top-40 -left-40 w-96 h-96 bg-[#FF2D20]/15 rounded-full blur-[140px] pointer-events-none animate-pulse"></div>
            <div class="absolute -bottom-40 -right-40 w-96 h-96 bg-indigo-500/15 rounded-full blur-[140px] pointer-events-none animate-pulse" style="animation-duration: 5s;"></div>

            <!-- Portfolio Card Wrapper -->
            <div class="relative w-full max-w-xl bg-white/80 dark:bg-zinc-900/80 backdrop-blur-2xl rounded-3xl shadow-2xl border border-white/50 dark:border-zinc-800/80 overflow-hidden animate-card-entrance">
                
                <!-- Accent Top Bar -->
                <div class="h-2 bg-gradient-to-r from-[#FF2D20] via-amber-500 to-[#FF2D20] bg-[length:200%_100%] animate-gradient-shift"></div>

                <div class="p-8 sm:p-10">
                    
                    <!-- Portfolio Header, Profile Picture & Interactive Mode Toggle Segment -->
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-8 pb-6 border-b border-zinc-200/80 dark:border-zinc-800">
                        <div class="flex items-center gap-4">
                            <!-- Interactive Profile Picture Upload Box -->
                            <label class="relative group cursor-pointer">
                                <div class="w-14 h-14 rounded-2xl bg-gradient-to-tr from-[#FF2D20] to-orange-400 flex items-center justify-center text-white font-bold text-lg shadow-lg shadow-[#FF2D20]/30 overflow-hidden border-2 border-white dark:border-zinc-800 transition-transform duration-300 group-hover:scale-105">
                                    <img v-if="profileImage" :src="profileImage" alt="Profile" class="w-full h-full object-cover" />
                                    <span v-else class="text-sm tracking-wider">JG</span>
                                </div>
                                <!-- Hover Overlay Icon -->
                                <div class="absolute inset-0 bg-black/40 rounded-2xl opacity-0 group-hover:opacity-100 transition-opacity flex items-center justify-center text-white text-[10px] font-semibold">
                                    Upload
                                </div>
                                <input type="file" accept="image/*" @change="handleImageUpload" class="hidden" />
                            </label>

                            <div>
                                <span class="text-[10px] font-extrabold uppercase tracking-widest text-[#FF2D20]">Developer Portfolio</span>
                                <h2 class="text-2xl font-black tracking-tight">Student Profile</h2>
                            </div>
                        </div>
                        
                        <!-- Light / Dark Segmented Switch Buttons -->
                        <div class="flex items-center bg-zinc-200/70 dark:bg-zinc-800 p-1 rounded-2xl border border-zinc-300 dark:border-zinc-700 shadow-inner">
                            <!-- Light Mode Button -->
                            <button @click="setTheme(false)" :class="{ 'bg-white text-amber-500 shadow-md font-bold': !isDarkMode, 'text-zinc-500 dark:text-zinc-400': isDarkMode }" class="flex items-center gap-1.5 px-3.5 py-1.5 rounded-xl text-xs transition-all duration-300 cursor-pointer">
                                <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3v1m0 16v1m9-9h-1M4 12H3m3.343-5.657l-.707-.707m12.728 12.728l-.707-.707M6.343 17.657l-.707.707M18.364 5.636l-.707.707M12 8a4 4 0 100 8 4 4 0 000-8z" />
                                </svg>
                                <span>Light</span>
                            </button>

                            <!-- Dark Mode Button -->
                            <button @click="setTheme(true)" :class="{ 'bg-zinc-900 text-indigo-400 shadow-md font-bold': isDarkMode, 'text-zinc-600': !isDarkMode }" class="flex items-center gap-1.5 px-3.5 py-1.5 rounded-xl text-xs transition-all duration-300 cursor-pointer">
                                <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                    <patprotocol=https
host=github.comh stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 12.79A9 9 0 1111.21 3 7 7 0 0021 12.79z" />
                                </svg>
                                <span>Dark</span>
                            </button>
                        </div>protocol=https
host=github.com
                    </div>
                    
                    <!-- Portfolio Form Fields Container -->
                    <div class="space-y-4">
                        
                        <!-- Student Name -->
                        <div class="group relative bg-zinc-50/80 dark:bg-zinc-800/50 border border-zinc-200 dark:border-zinc-800 rounded-2xl p-4 transition-all duration-300 hover:border-[#FF2D20]/50 dark:hover:border-[#FF2D20]/50 hover:shadow-lg focus-within:ring-2 focus-within:ring-[#FF2D20] focus-within:bg-white dark:focus-within:bg-zinc-900 animate-slide-in-1">
                            <label class="block text-[11px] font-bold uppercase tracking-wider text-zinc-400 dark:text-zinc-500 mb-1 transition-colors group-focus-within:text-[#FF2D20]">Student Name</label>
                            <input v-model="studentName" type="text" placeholder="e.g. Jillian Gutierrez" class="w-full bg-transparent font-semibold text-zinc-800 dark:text-zinc-100 placeholder-zinc-400 dark:placeholder-zinc-600 focus:outline-none text-base" />
                        </div>
                        
                        <!-- Student Number -->
                        <div class="group relative bg-zinc-50/80 dark:bg-zinc-800/50 border border-zinc-200 dark:border-zinc-800 rounded-2xl p-4 transition-all duration-300 hover:border-[#FF2D20]/50 dark:hover:border-[#FF2D20]/50 hover:shadow-lg focus-within:ring-2 focus-within:ring-[#FF2D20] focus-within:bg-white dark:focus-within:bg-zinc-900 animate-slide-in-2">
                            <label class="block text-[11px] font-bold uppercase tracking-wider text-zinc-400 dark:text-zinc-500 mb-1 transition-colors group-focus-within:text-[#FF2D20]">Student Number</label>
                            <input v-model="studentNumber" type="text" placeholder="e.g. 0124-0000" class="w-full bg-transparent font-semibold text-zinc-800 dark:text-zinc-100 placeholder-zinc-400 dark:placeholder-zinc-600 focus:outline-none text-base" />
                        </div>
                        
                        <!-- Course -->
                        <div class="group relative bg-zinc-50/80 dark:bg-zinc-800/50 border border-zinc-200 dark:border-zinc-800 rounded-2xl p-4 transition-all duration-300 hover:border-[#FF2D20]/50 dark:hover:border-[#FF2D20]/50 hover:shadow-lg focus-within:ring-2 focus-within:ring-[#FF2D20] focus-within:bg-white dark:focus-within:bg-zinc-900 animate-slide-in-3">
                            <label class="block text-[11px] font-bold uppercase tracking-wider text-zinc-400 dark:text-zinc-500 mb-1 transition-colors group-focus-within:text-[#FF2D20]">Course</label>
                            <input v-model="course" type="text" placeholder="e.g. BS Information Technology" class="w-full bg-transparent font-semibold text-zinc-800 dark:text-zinc-100 placeholder-zinc-400 dark:placeholder-zinc-600 focus:outline-none text-base" />
                        </div>
                        
                        <!-- Section -->
                        <div class="group relative bg-zinc-50/80 dark:bg-zinc-800/50 border border-zinc-200 dark:border-zinc-800 rounded-2xl p-4 transition-all duration-300 hover:border-[#FF2D20]/50 dark:hover:border-[#FF2D20]/50 hover:shadow-lg focus-within:ring-2 focus-within:ring-[#FF2D20] focus-within:bg-white dark:focus-within:bg-zinc-900 animate-slide-in-4">
                            <label class="block text-[11px] font-bold uppercase tracking-wider text-zinc-400 dark:text-zinc-500 mb-1 transition-colors group-focus-within:text-[#FF2D20]">Section</label>
                            <input v-model="section" type="text" placeholder="e.g. 3B" class="w-full bg-transparent font-semibold text-zinc-800 dark:text-zinc-100 placeholder-zinc-400 dark:placeholder-zinc-600 focus:outline-none text-base" />
                        </div>
                        
                        <!-- Subject -->
                        <div class="group relative bg-zinc-50/80 dark:bg-zinc-800/50 border border-zinc-200 dark:border-zinc-800 rounded-2xl p-4 transition-all duration-300 hover:border-[#FF2D20]/50 dark:hover:border-[#FF2D20]/50 hover:shadow-lg focus-within:ring-2 focus-within:ring-[#FF2D20] focus-within:bg-white dark:focus-within:bg-zinc-900 animate-slide-in-5">
                            <label class="block text-[11px] font-bold uppercase tracking-wider text-zinc-400 dark:text-zinc-500 mb-1 transition-colors group-focus-within:text-[#FF2D20]">Subject</label>
                            <input v-model="subject" type="text" placeholder="e.g. Integrative Programming Technology" class="w-full bg-transparent font-semibold text-zinc-800 dark:text-zinc-100 placeholder-zinc-400 dark:placeholder-zinc-600 focus:outline-none text-base" />
                        </div>
                        
                        <!-- Portfolio Footer Date Stamp -->
                        <div class="flex items-center justify-between pt-5 px-2 text-sm border-t border-zinc-200/80 dark:border-zinc-800 animate-fade-in">
                            <span class="font-medium text-zinc-400">Portfolio Date</span>
                            <span class="font-bold text-[#FF2D20] bg-[#FF2D20]/10 px-3.5 py-1.5 rounded-full text-xs shadow-sm">{{ currentDate }}</span>
                        </div>

                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<style scoped>
@keyframes cardEntrance {
    from {
        opacity: 0;
        transform: scale(0.93) translateY(35px);
    }
    to {
        opacity: 1;
        transform: scale(1) translateY(0);
    }
}

@keyframes fadeIn {
    from {
        opacity: 0;
        transform: translateY(-8px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@keyframes slideInUp {
    from {
        opacity: 0;
        transform: translateY(20px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@keyframes gradientShift {
    0% { background-position: 0% 50%; }
    50% { background-position: 100% 50%; }
    100% { background-position: 0% 50%; }
}

.animate-card-entrance {
    animation: cardEntrance 0.7s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}

.animate-fade-in {
    animation: fadeIn 0.6s ease-out forwards;
}

.animate-gradient-shift {
    animation: gradientShift 6s ease infinite;
}

/* Staggered entrance animations for inputs */
.animate-slide-in-1 { animation: slideInUp 0.5s ease 0.1s both; }
.animate-slide-in-2 { animation: slideInUp 0.5s ease 0.2s both; }
.animate-slide-in-3 { animation: slideInUp 0.5s ease 0.3s both; }
.animate-slide-in-4 { animation: slideInUp 0.5s ease 0.4s both; }
.animate-slide-in-5 { animation: slideInUp 0.5s ease 0.5s both; }
</style>
