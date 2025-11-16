<template>
  <div class="min-h-screen bg-white text-gray-900">
    <header class="flex items-center justify-between px-6 py-4">
      <div class="flex items-center gap-4">
        <div class="flex items-center gap-2">
          <button @click="showSidebar = !showSidebar" aria-label="Toggle menu" class="p-2 rounded hover:bg-gray-100">
            <svg class="w-6 h-6 text-gray-700" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
              <path d="M4 6h16M4 12h16M4 18h16" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </button>

          <div class="w-10 h-10 rounded bg-white flex items-center justify-center overflow-hidden shadow-sm">
            <img src="/Images/png-transparent-google-logo-meet-new-google-new-logos-icon-thumbnail.png" alt="Google Meet" class="w-full h-full object-contain bg-white" />
          </div>

          <span class="text-lg font-semibold ml-2">Google Meet</span>
        </div>
      </div>

      <div class="flex items-center gap-4 text-sm text-gray-500">
        <div class="hidden md:flex items-center gap-4">
          <div class="text-xs">9:26 PM · Sat, Nov 15</div>
          <button class="p-2 rounded hover:bg-gray-100">❓</button>
          <button class="p-2 rounded hover:bg-gray-100">⚙️</button>
          <div class="w-8 h-8 rounded-full bg-gray-300"></div>
        </div>
      </div>
    </header>

    <div class="flex">
      <nav :class="['w-60 bg-white min-h-[calc(100vh-64px)]', showSidebar ? 'block absolute z-40 left-0 top-16 lg:static lg:block' : 'hidden']">
        <div class="px-4 py-6">
          <ul class="space-y-3">
            <li class="flex items-center gap-3 p-2 rounded-full bg-blue-50 text-blue-600 text-lg cursor-pointer">
              <svg class="w-7 h-7 text-blue-600" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
                <path d="M15 10l4-3v10l-4-3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
                <rect x="3" y="6" width="12" height="12" rx="2" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
                <circle cx="9.5" cy="12" r="2" stroke="currentColor" stroke-width="1.5"/>
                <path d="M9.5 11v2M8.5 12h2" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
              </svg>
              <span class="text-blue-600 font-semibold">Meetings</span>
            </li>
            <li class="flex items-center gap-3 p-2 rounded-full hover:bg-gray-100 text-gray-600 text-lg cursor-pointer">
              <svg class="w-7 h-7 text-gray-500" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                <path d="M22 16.92V21a1 1 0 0 1-1 1 19.86 19.86 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6A19.86 19.86 0 0 1 2.08 3.11 1 1 0 0 1 3 2h4.09a1 1 0 0 1 1 .75c.12.6.35 1.92.35 1.92a1 1 0 0 1-.24.95l-1.6 1.6a15.05 15.05 0 0 0 6 6l1.6-1.6a1 1 0 0 1 .95-.24s1.32.23 1.92.35a1 1 0 0 1 .75 1V17z" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"/>
              </svg>
              <span class="font-semibold">Calls</span>
            </li>
          </ul>
        </div>
      </nav>

      <main class="flex-1 px-8 py-10">
        <div class="max-w-4xl mx-auto text-center">
          <h1 class="text-4xl md:text-5xl font-semibold leading-tight">
            Video calls and meetings for
            <span class="block">everyone</span>
          </h1>

          <p class="text-gray-500 mt-4 text-lg md:text-xl">
            Connect, collaborate, and celebrate from anywhere with
            <span class="block font-semibold">Google Meet</span>
          </p>

          <div class="mt-8 flex items-center justify-center gap-4">
            <div class="relative" ref="menuWrapper">
              <button @click.stop="showMenu = !showMenu" ref="menuButton" class="bg-blue-600 text-white px-4 py-3 rounded-md shadow hover:bg-blue-700 flex items-center gap-2 cursor-pointer">
                <svg class="w-6 h-6 text-white" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
                  <path d="M15 10l4-3v10l-4-3" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                  <rect x="3" y="6" width="12" height="12" rx="2" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                  <circle cx="9.5" cy="12" r="2" stroke="currentColor" stroke-width="2"/>
                  <path d="M9.5 11v2M8.5 12h2" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                </svg>
                New meeting
              </button>

              <!-- Popup menu appears centered over the button -->
              <div v-if="showMenu" class="absolute left-1/2 top-1/2 transform -translate-x-1/2 -translate-y-1/2 w-64 bg-gray-100 rounded-md shadow-sm z-50" @click.stop>
                <div class="p-3">
                  <button class="w-full flex items-center gap-3 p-3 rounded hover:bg-gray-200 text-black text-sm" @click="onCreateLater">
                    <svg class="w-5 h-5 text-black" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                      <path d="M8 7V3h8v4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
                      <rect x="3" y="7" width="18" height="13" rx="2" stroke="currentColor" stroke-width="1.5"/>
                      <path d="M12 11v6M9 14h6" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
                    </svg>
                    <span>Create a meeting for later</span>
                  </button>

                  <button class="w-full flex items-center gap-3 p-3 rounded hover:bg-gray-200 text-black text-sm mt-1" @click="onStartNow">
                    <svg class="w-5 h-5 text-black" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                      <path d="M15 10l4-3v10l-4-3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
                      <rect x="3" y="6" width="12" height="12" rx="2" stroke="currentColor" stroke-width="1.5"/>
                      <circle cx="9.5" cy="12" r="2" stroke="currentColor" stroke-width="1.5"/>
                    </svg>
                    <span>Start an instant meeting</span>
                  </button>

                  <button class="w-full flex items-center gap-3 p-3 rounded hover:bg-gray-200 text-black text-sm mt-1" @click="onSchedule">
                    <svg class="w-5 h-5 text-black" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                      <rect x="3" y="4" width="18" height="16" rx="2" stroke="currentColor" stroke-width="1.5"/>
                      <path d="M16 2v4M8 2v4M3 10h18" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
                      <path d="M17 14h-4v4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
                    </svg>
                    <span>Schedule meeting</span>
                  </button>
                </div>
              </div>
            </div>

            <div class="flex items-center gap-3">
              <div :class="['flex items-center rounded-2xl p-3 w-[280px] max-w-full', isFocused ? 'border-2 border-blue-600' : 'border border-black']">
                <svg class="w-5 h-5 text-gray-400 mr-2" viewBox="0 0 640 640" fill="currentColor" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
                  <path d="M96 128C60.7 128 32 156.7 32 192L32 448C32 483.3 60.7 512 96 512L544 512C579.3 512 608 483.3 608 448L608 192C608 156.7 579.3 128 544 128L96 128zM112 192L144 192C152.8 192 160 199.2 160 208L160 240C160 248.8 152.8 256 144 256L112 256C103.2 256 96 248.8 96 240L96 208C96 199.2 103.2 192 112 192zM96 304C96 295.2 103.2 288 112 288L144 288C152.8 288 160 295.2 160 304L160 336C160 344.8 152.8 352 144 352L112 352C103.2 352 96 344.8 96 336L96 304zM208 192L240 192C248.8 192 256 199.2 256 208L256 240C256 248.8 248.8 256 240 256L208 256C199.2 256 192 248.8 192 240L192 208C192 199.2 199.2 192 208 192zM192 304C192 295.2 199.2 288 208 288L240 288C248.8 288 256 295.2 256 304L256 336C256 344.8 248.8 352 240 352L208 352C199.2 352 192 344.8 192 336L192 304zM208 384L432 384C440.8 384 448 391.2 448 400L448 432C448 440.8 440.8 448 432 448L208 448C199.2 448 192 440.8 192 432L192 400C192 391.2 199.2 384 208 384zM288 208C288 199.2 295.2 192 304 192L336 192C344.8 192 352 199.2 352 208L352 240C352 248.8 344.8 256 336 256L304 256C295.2 256 288 248.8 288 240L288 208zM304 288L336 288C344.8 288 352 295.2 352 304L352 336C352 344.8 344.8 352 336 352L304 352C295.2 352 288 344.8 288 336L288 304C288 295.2 295.2 288 304 288zM384 208C384 199.2 391.2 192 400 192L432 192C440.8 192 448 199.2 448 208L448 240C448 248.8 440.8 256 432 256L400 256C391.2 256 384 248.8 384 240L384 208zM400 288L432 288C440.8 288 448 295.2 448 304L448 336C448 344.8 440.8 352 432 352L400 352C391.2 352 384 344.8 384 336L384 304C384 295.2 391.2 288 400 288zM480 208C480 199.2 487.2 192 496 192L528 192C536.8 192 544 199.2 544 208L544 240C544 248.8 536.8 256 528 256L496 256C487.2 256 480 248.8 480 240L480 208zM496 288L528 288C536.8 288 544 295.2 544 304L544 336C544 344.8 536.8 352 528 352L496 352C487.2 352 480 344.8 480 336L480 304C480 295.2 487.2 288 496 288z"/>
                </svg>
                <input
                  v-model="meetingCode"
                  @focus="isFocused = true"
                  @blur="isFocused = false"
                  class="outline-none flex-1 bg-transparent text-sm"
                  placeholder="Enter a code or link"
                  aria-label="Meeting code or link"
                />
              </div>

              <button
                :disabled="!isJoinEnabled"
                :class="['text-sm ml-0 px-4 py-2 rounded-md', isJoinEnabled ? 'bg-blue-600 text-white cursor-pointer hover:bg-blue-700' : 'bg-gray-100 text-gray-400 cursor-not-allowed']"
                @click="onJoin"
              >
                Join
              </button>
            </div>
          </div>

          <hr class="my-10" />

          <div class="mt-6">
            <div class="h-48 flex items-center justify-center">
              <!-- Illustration placeholder similar layout to screenshot -->
              <div class="w-64 h-40 bg-gray-100 rounded-lg flex items-center justify-center">
                <svg class="w-32 h-24 text-gray-300" viewBox="0 0 200 150" fill="none">
                  <rect x="10" y="10" width="60" height="40" rx="6" fill="#E6EEF8"/>
                  <rect x="80" y="15" width="50" height="30" rx="6" fill="#EDEFF7"/>
                  <circle cx="160" cy="40" r="14" fill="#FFE9D6"/>
                </svg>
              </div>
            </div>

            <div class="mt-8 text-center">
              <h3 class="text-lg font-medium">Capture and share recordings</h3>
              <p class="text-gray-500 mt-2">Once started, recordings are saved to your Google Drive and can be shared with others</p>
              <div class="mt-4">
                <button class="bg-blue-600 text-white px-4 py-2 rounded-md">Start trial</button>
              </div>
            </div>

            <div class="mt-6 flex items-center justify-center gap-2 text-gray-400">
              <button class="w-8 h-8 border rounded-full">‹</button>
              <div class="flex items-center gap-2">
                <span class="w-2 h-2 bg-gray-300 rounded-full"></span>
                <span class="w-2 h-2 bg-gray-300 rounded-full"></span>
                <span class="w-2 h-2 bg-blue-600 rounded-full"></span>
                <span class="w-2 h-2 bg-gray-300 rounded-full"></span>
                <span class="w-2 h-2 bg-gray-300 rounded-full"></span>
              </div>
              <button class="w-8 h-8 border rounded-full">›</button>
            </div>
          </div>
        </div>
      </main>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'

const showSidebar = ref(true)

const meetingCode = ref('')
const isFocused = ref(false)

const isJoinEnabled = computed(() => meetingCode.value && meetingCode.value.trim().length > 0)

const showMenu = ref(false)
const menuWrapper = ref(null)
const menuButton = ref(null)

function onJoin() {
  if (!isJoinEnabled.value) return
  // placeholder: handle join action
  alert(`Joining: ${meetingCode.value}`)
}

function onCreateLater() {
  showMenu.value = false
  alert('Create a meeting for later')
}

function onStartNow() {
  showMenu.value = false
  alert('Starting instant meeting')
}

function onSchedule() {
  showMenu.value = false
  alert('Schedule meeting')
}

function handleDocumentClick(e) {
  if (!showMenu.value) return
  const wrapper = menuWrapper.value
  const button = menuButton.value
  if (wrapper && (wrapper.contains(e.target) || (button && button.contains(e.target)))) return
  showMenu.value = false
}

onMounted(() => document.addEventListener('click', handleDocumentClick))
onBeforeUnmount(() => document.removeEventListener('click', handleDocumentClick))
</script>
