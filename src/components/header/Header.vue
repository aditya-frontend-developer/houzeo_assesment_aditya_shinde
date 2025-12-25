<template>
  <header class="bg-white border-b border-gray-200 sticky top-0 z-50 shadow-sm">
    <div class="max-w-[1920px] mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-14 lg:h-20">
        
        <button @click="mobileMenuOpen = !mobileMenuOpen" class="lg:hidden p-2 text-gray-700">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        </button>

        
        <div class="flex-1 flex justify-center lg:justify-start">
          <div class="flex items-center gap-2">
            <img :src="logoUrl" alt="Houzeo Logo" class="h-7 lg:h-10 w-auto"></img>
          </div>
        </div>

        
        <nav class="hidden lg:flex items-center gap-4 flex-1 ml-8 flex-nowrap">
          
          <div 
            class="relative flex-shrink-0"
            @mouseenter="openDropdown = 'product'"
            @mouseleave="openDropdown = null"
          >
            <button class="text-gray-700 hover:text-blue-600 text-sm font-medium transition-colors flex items-center gap-1 whitespace-nowrap">
              Product
              <img src="../../assets/images/drop_down.svg" alt="Arrow Down" class="w-3 h-3">
            </button>
            <div v-if="openDropdown === 'product'" class="absolute top-full left-0 mt-2 w-48 bg-white rounded-lg shadow-lg border border-gray-200 py-2 z-50">
              <a href="#" class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-50 hover:text-blue-600">Features</a>
              <a href="#" class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-50 hover:text-blue-600">Pricing Plans</a>
              <a href="#" class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-50 hover:text-blue-600">Compare Plans</a>
            </div>
          </div>

          <a href="#" class="text-gray-700 hover:text-blue-600 text-sm font-medium transition-colors whitespace-nowrap flex-shrink-0">How Houzeo Works</a>
          <a href="#" class="text-gray-700 hover:text-blue-600 text-sm font-medium transition-colors whitespace-nowrap flex-shrink-0">Reviews</a>

          
          <div 
            class="relative flex-shrink-0"
            @mouseenter="openDropdown = 'buy'"
            @mouseleave="openDropdown = null"
          >
            <button class="text-gray-700 hover:text-blue-600 text-sm font-medium transition-colors flex items-center gap-1 whitespace-nowrap">
              Buy
              <img src="../../assets/images/drop_down.svg" alt="Arrow Down" class="w-3 h-3">
            </button>
            <div v-if="openDropdown === 'buy'" class="absolute top-full left-0 mt-2 w-48 bg-white rounded-lg shadow-lg border border-gray-200 py-2 z-50">
              <a href="#" class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-50 hover:text-blue-600">Browse Homes</a>
              <a href="#" class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-50 hover:text-blue-600">Saved Searches</a>
              <a href="#" class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-50 hover:text-blue-600">Market Trends</a>
              <a href="#" class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-50 hover:text-blue-600">Buyer's Guide</a>
            </div>
          </div>

          
          <div 
            class="relative flex-shrink-0"
            @mouseenter="openDropdown = 'sell'"
            @mouseleave="openDropdown = null"
          >
            <button class="text-gray-700 hover:text-blue-600 text-sm font-medium transition-colors flex items-center gap-1 whitespace-nowrap">
              Sell
              <img src="../../assets/images/drop_down.svg" alt="Arrow Down" class="w-3 h-3">
            </button>
            <div v-if="openDropdown === 'sell'" class="absolute top-full left-0 mt-2 w-48 bg-white rounded-lg shadow-lg border border-gray-200 py-2 z-50">
              <a href="#" class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-50 hover:text-blue-600">List Your Home</a>
              <a href="#" class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-50 hover:text-blue-600">FSBO Services</a>
              <a href="#" class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-50 hover:text-blue-600">Seller's Guide</a>
              <a href="#" class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-50 hover:text-blue-600">Home Valuation</a>
            </div>
          </div>

          <a href="#" class="text-gray-700 hover:text-blue-600 text-sm font-medium transition-colors whitespace-nowrap flex-shrink-0">Pricing</a>

          
          <div 
            class="relative flex-shrink-0"
            @mouseenter="openDropdown = 'resources'"
            @mouseleave="openDropdown = null"
          >
            <button class="text-gray-700 hover:text-blue-600 text-sm font-medium transition-colors flex items-center gap-1 whitespace-nowrap">
              Resources
              <img src="../../assets/images/drop_down.svg" alt="Arrow Down" class="w-3 h-3">
            </button>
            <div v-if="openDropdown === 'resources'" class="absolute top-full left-0 mt-2 w-48 bg-white rounded-lg shadow-lg border border-gray-200 py-2 z-50">
              <a href="#" class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-50 hover:text-blue-600">Blog</a>
              <a href="#" class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-50 hover:text-blue-600">Help Center</a>
              <a href="#" class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-50 hover:text-blue-600">Guides & Tips</a>
              <a href="#" class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-50 hover:text-blue-600">Market Reports</a>
              <a href="#" class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-50 hover:text-blue-600">Contact Support</a>
            </div>
          </div>

          <a href="#" class="text-gray-700 hover:text-blue-600 text-sm font-medium transition-colors whitespace-nowrap flex-shrink-0">Sign In</a>
        </nav>

        
        <div class="flex items-center gap-3 lg:gap-6">
          
          <button class="lg:hidden p-2 text-gray-700">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z" />
            </svg>
          </button>

          
          <div class="hidden xl:block text-sm text-gray-600">
            <span>(844) 448-0110</span><br>
            <span class="text-dark-400">(9am to 6pm CST, Mon-Sat)</span>
          </div>
          
          
          <button class="hidden lg:block text-white px-4 py-2 lg:px-6 lg:py-2.5 rounded-md text-sm font-medium transition-all whitespace-nowrap hover:opacity-90" style="background: linear-gradient(270deg, #0E5293 0%, #2876C1 97.2%);">
            Start Free Listing
          </button>
        </div>
      </div>

      
      <div v-if="mobileMenuOpen" class="lg:hidden border-t border-gray-200 py-4">
        <nav class="flex flex-col gap-2">
          
          <div>
            <button @click="mobileDropdown === 'product' ? mobileDropdown = null : mobileDropdown = 'product'" class="w-full flex items-center justify-between text-gray-700 hover:text-blue-600 text-sm font-medium py-2">
              <span>Product</span>
              <svg class="w-4 h-4 transition-transform" :class="{ 'rotate-180': mobileDropdown === 'product' }" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
              </svg>
            </button>
            <div v-if="mobileDropdown === 'product'" class="pl-4 mt-1 space-y-1">
              <a href="#" class="block py-2 text-sm text-gray-600 hover:text-blue-600">Features</a>
              <a href="#" class="block py-2 text-sm text-gray-600 hover:text-blue-600">Pricing Plans</a>
              <a href="#" class="block py-2 text-sm text-gray-600 hover:text-blue-600">Compare Plans</a>
            </div>
          </div>

          <a href="#" class="text-gray-700 hover:text-blue-600 text-sm font-medium py-2">How Houzeo Works</a>
          <a href="#" class="text-gray-700 hover:text-blue-600 text-sm font-medium py-2">Reviews</a>

          
          <div>
            <button @click="mobileDropdown === 'buy' ? mobileDropdown = null : mobileDropdown = 'buy'" class="w-full flex items-center justify-between text-gray-700 hover:text-blue-600 text-sm font-medium py-2">
              <span>Buy</span>
              <svg class="w-4 h-4 transition-transform" :class="{ 'rotate-180': mobileDropdown === 'buy' }" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
              </svg>
            </button>
            <div v-if="mobileDropdown === 'buy'" class="pl-4 mt-1 space-y-1">
              <a href="#" class="block py-2 text-sm text-gray-600 hover:text-blue-600">Browse Homes</a>
              <a href="#" class="block py-2 text-sm text-gray-600 hover:text-blue-600">Saved Searches</a>
              <a href="#" class="block py-2 text-sm text-gray-600 hover:text-blue-600">Market Trends</a>
              <a href="#" class="block py-2 text-sm text-gray-600 hover:text-blue-600">Buyer's Guide</a>
            </div>
          </div>

          
          <div>
            <button @click="mobileDropdown === 'sell' ? mobileDropdown = null : mobileDropdown = 'sell'" class="w-full flex items-center justify-between text-gray-700 hover:text-blue-600 text-sm font-medium py-2">
              <span>Sell</span>
              <svg class="w-4 h-4 transition-transform" :class="{ 'rotate-180': mobileDropdown === 'sell' }" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
              </svg>
            </button>
            <div v-if="mobileDropdown === 'sell'" class="pl-4 mt-1 space-y-1">
              <a href="#" class="block py-2 text-sm text-gray-600 hover:text-blue-600">List Your Home</a>
              <a href="#" class="block py-2 text-sm text-gray-600 hover:text-blue-600">FSBO Services</a>
              <a href="#" class="block py-2 text-sm text-gray-600 hover:text-blue-600">Seller's Guide</a>
              <a href="#" class="block py-2 text-sm text-gray-600 hover:text-blue-600">Home Valuation</a>
            </div>
          </div>

          <a href="#" class="text-gray-700 hover:text-blue-600 text-sm font-medium py-2">Pricing</a>

          
          <div>
            <button @click="mobileDropdown === 'resources' ? mobileDropdown = null : mobileDropdown = 'resources'" class="w-full flex items-center justify-between text-gray-700 hover:text-blue-600 text-sm font-medium py-2">
              <span>Resources</span>
              <svg class="w-4 h-4 transition-transform" :class="{ 'rotate-180': mobileDropdown === 'resources' }" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
              </svg>
            </button>
            <div v-if="mobileDropdown === 'resources'" class="pl-4 mt-1 space-y-1">
              <a href="#" class="block py-2 text-sm text-gray-600 hover:text-blue-600">Blog</a>
              <a href="#" class="block py-2 text-sm text-gray-600 hover:text-blue-600">Help Center</a>
              <a href="#" class="block py-2 text-sm text-gray-600 hover:text-blue-600">Guides & Tips</a>
              <a href="#" class="block py-2 text-sm text-gray-600 hover:text-blue-600">Market Reports</a>
              <a href="#" class="block py-2 text-sm text-gray-600 hover:text-blue-600">Contact Support</a>
            </div>
          </div>

          <a href="#" class="text-gray-700 hover:text-blue-600 text-sm font-medium py-2">Sign In</a>
          <div class="text-sm text-gray-600 pt-2 border-t border-gray-200 mt-2">
            <span>(844) 448-0110</span>
            <span class="text-gray-400 ml-1">(9am to 6pm CST, Mon-Sat)</span>
          </div>
        </nav>
      </div>
    </div>
  </header>
</template>

<script setup>
import { ref } from 'vue'
import logoUrl from '../../assets/images/logo/houzeo_log.svg'

const mobileMenuOpen = ref(false)
const openDropdown = ref(null) // For desktop dropdowns
const mobileDropdown = ref(null) // For mobile dropdowns
</script>

