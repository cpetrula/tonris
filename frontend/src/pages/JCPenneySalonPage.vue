<script setup lang="ts">
// Private pitch page for JCPenney Beauty & Salon — not indexed.
// Companion to the recorded after-hours booking demo.
import { ref, computed, onMounted } from 'vue'

onMounted(() => {
  const existing = document.querySelector('meta[name="robots"]')
  if (existing) existing.setAttribute('content', 'noindex, nofollow')
  else {
    const m = document.createElement('meta')
    m.name = 'robots'
    m.content = 'noindex, nofollow'
    document.head.appendChild(m)
  }
  document.title = 'JCPenney Salon × Criton — Pilot proposal'
})

const audioEl = ref<HTMLAudioElement | null>(null)
const isPlaying = ref(false)
const currentTime = ref(0)
const duration = ref(0)

const progressPct = computed(() => {
  if (!duration.value) return 0
  return (currentTime.value / duration.value) * 100
})

const fmt = (s: number) => {
  if (!isFinite(s)) return '0:00'
  const m = Math.floor(s / 60)
  const sec = Math.floor(s % 60).toString().padStart(2, '0')
  return `${m}:${sec}`
}

function togglePlay() {
  const a = audioEl.value
  if (!a) return
  if (a.paused) { a.play(); isPlaying.value = true }
  else { a.pause(); isPlaying.value = false }
}

function onTimeUpdate() { currentTime.value = audioEl.value?.currentTime || 0 }
function onLoaded() { duration.value = audioEl.value?.duration || 0 }
function onEnded() { isPlaying.value = false }

const beats = [
  {
    t: '0:00',
    label: 'Recording consent + warm open',
    body: 'Customer reaches the booking line at 9 PM. Recording consent captured in the first sentence — the call that today rolls to voicemail starts here.'
  },
  {
    t: '0:12',
    label: 'Service captured',
    body: 'Customer asks for a haircut for tomorrow morning. The agent captures the service type cleanly, no hold music.'
  },
  {
    t: '0:25',
    label: 'Slot offered directly',
    body: 'No "let me check the calendar." A 9:30 AM slot is presented immediately. Customer accepts.'
  },
  {
    t: '0:42',
    label: 'Identity captured',
    body: 'Name and phone number captured in one turn. Even when delivered messily, the agent parses both fields cleanly.'
  },
  {
    t: '0:55',
    label: 'Read-back, confirmation, close',
    body: 'Booking is read back, customer confirms, agent fires SMS confirmation, call ends. Total runtime: 68 seconds.'
  }
]

const valueProps = [
  {
    icon: 'pi pi-clock',
    title: 'Never sleeps',
    body: 'Answers calls at 6:30 AM, 11 PM, weekends, holidays. The bookings that today roll to voicemail get captured — at every store, every day.'
  },
  {
    icon: 'pi pi-users',
    title: 'Never calls in sick',
    body: 'No no-show receptionists, no ghosting front desks, no "I forgot to check the messages." Same answer rate at every location.'
  },
  {
    icon: 'pi pi-database',
    title: 'Structured at the source',
    body: 'Service, date, time, name, phone — captured as data, not a voicemail your team has to listen to. Ready for the front desk, with no voicemail to transcribe.'
  },
  {
    icon: 'pi pi-language',
    title: 'Multilingual',
    body: 'Built on voice infrastructure that supports Spanish and many other languages. Spanish-speaking clients get the same booking flow.'
  }
]

const proofPoints = [
  { title: 'How many calls go unanswered', body: 'The baseline counts after-hours and unanswered calls at the salon today. The pilot counts how many the assistant now answers.' },
  { title: 'How many become bookings', body: 'Every booking the assistant makes is logged with its time, so after-hours bookings are counted, not estimated.' },
  { title: 'Whether chairs stay full', body: 'No-shows and cancellations against the baseline, with reminders and the waitlist turned on.' },
]

const pilotSteps = [
  { when: 'Weeks 1–2', title: 'Set up', body: 'Load the service menu, prices, stylists, schedules and hours. The salon line forwards to the assistant after hours and whenever it rings out. Test calls with the salon manager, and a baseline of current call and booking numbers.' },
  { when: 'Weeks 3–4', title: 'Answering', body: 'The assistant answers after-hours and unanswered calls, answers questions and books appointments. Every booking gets a confirmation text, and the manager gets a daily digest.' },
  { when: 'Weeks 5–7', title: 'Filling chairs', body: 'Turn on reminder texts and the waitlist, so a cancellation is offered to waiting clients instead of sitting empty.' },
  { when: 'Week 8', title: 'Review', body: 'Compare the salon with its own baseline, then decide together whether to expand, change or stop.' },
]

const pilotNeeds = [
  'An executive sponsor and the salon manager on board',
  'The service menu, prices and stylist schedules',
  'Approval to forward the salon line after hours and when unanswered',
  'Baseline numbers: calls, bookings, no-shows and cancellations',
  'Sign-off on the greeting and script before the first live call',
]

const pilotMeasures = [
  'Calls answered that would have rung out',
  'Bookings made after hours',
  'No-show rate',
  'Cancellations refilled from the waitlist',
  'Front-desk time on the phone',
  'Client opt-outs and complaints',
]

const capabilityGroups = [
  {
    title: 'On the phone with clients',
    items: [
      { name: 'Answers every call, day and night', body: 'Its own number. The salon line forwards to it after hours and whenever nobody picks up.' },
      { name: 'Books by stylist and service', body: "Checks each stylist's open times against the length of the service and books the slot on the call." },
      { name: 'Finds, moves and cancels appointments', body: "Looks up the caller's appointment and cancels it or books a new time." },
      { name: 'Answers salon questions', body: 'Services, prices, hours and location, from the menu and details the salon loads.' },
      { name: 'Asks consent to record', body: 'Every call opens by saying it is an AI assistant and asking to record, as California requires.' },
      { name: 'Speaks Spanish', body: 'The voice platform supports Spanish and many other languages, turned on during setup.' },
    ],
  },
  {
    title: 'By text, after the call',
    items: [
      { name: 'Confirmation text', body: 'Sent the moment an appointment is booked: service, date and time.' },
      { name: 'Reminder text', body: 'Sent before every appointment, 24 hours ahead by default, and adjustable per salon.' },
      { name: 'Waitlist that fills open chairs', body: 'When a chair opens, the next client on the waitlist gets a text. Reply YES and it is booked. No reply within the window, and it goes to the next client.' },
      { name: 'Opt-out honored', body: 'Clients reply STOP to stop texts, and the salon never texts them again.' },
    ],
  },
  {
    title: 'For the salon team',
    items: [
      { name: 'Stylists update their own schedule by phone', body: 'A stylist calls in, is recognized by their own number, and changes their hours or days off.' },
      { name: 'Every call logged', body: 'A summary and a full transcript of every call, in one call log.' },
      { name: 'Daily digest', body: "An email each morning with today's and tomorrow's appointments." },
      { name: 'Dashboard', body: 'Appointments, stylists, services, locations and reports in one place, for one salon or many.' },
    ],
  },
]

</script>

<template>
  <div class="jcp-theme bg-[color:var(--criton-bg)] text-[color:var(--criton-text)] min-h-screen">

    <!-- Minimal Criton-branded header -->
    <header class="border-b border-[color:var(--criton-border)] bg-[color:var(--criton-bg)]">
      <div class="max-w-6xl mx-auto px-6 lg:px-8 py-4 flex items-center justify-between">
        <div class="flex items-center gap-3">
          <img src="/criton-logo.svg" alt="Criton" class="w-8 h-8" />
          <span class="font-display text-lg font-bold tracking-tight">CRITON</span>
        </div>
        <span class="criton-eyebrow text-[color:var(--criton-text-dim)]">AI Studio · Los Angeles</span>
      </div>
    </header>

    <!-- HERO -->
    <section class="criton-hero-bg relative overflow-hidden">
      <div class="max-w-6xl mx-auto px-6 lg:px-8 pt-24 pb-20 md:pt-32 md:pb-24">
        <div class="text-center">
          <div class="criton-pill mb-7">JCPenney Beauty &amp; Salon × Criton</div>
          <h1
            class="font-display font-bold text-5xl md:text-6xl lg:text-7xl leading-[1.05] tracking-tight mb-6 max-w-4xl mx-auto"
          >
            Recover the bookings you're<br />
            <span class="italic criton-accent">losing after 6 PM.</span>
          </h1>
          <p
            class="text-lg md:text-xl text-[color:var(--criton-text-muted)] max-w-2xl mx-auto mb-12 leading-relaxed"
          >
            A 24/7 voice booking line for the JCPenney Salon network. Never calls
            in sick, never on vacation, never lets a phone ring out. Drops every
            booking as a structured record, with a confirmation text to the client.
          </p>
        </div>

        <!-- AUDIO PLAYER -->
        <div class="max-w-3xl mx-auto">
          <div class="criton-card rounded-xl p-7 md:p-9">
            <div class="flex items-center justify-between mb-5">
              <p class="criton-eyebrow">Listen — sample after-hours booking</p>
              <span class="text-xs text-[color:var(--criton-text-dim)] font-mono">
                {{ fmt(currentTime) }} / {{ fmt(duration) }}
              </span>
            </div>

            <div class="flex items-center gap-5">
              <button
                @click="togglePlay"
                class="flex-shrink-0 w-14 h-14 rounded-full jcp-play flex items-center justify-center hover:scale-105 transition-transform"
                :aria-label="isPlaying ? 'Pause' : 'Play'"
              >
                <i :class="['pi text-xl', isPlaying ? 'pi-pause' : 'pi-play']"></i>
              </button>

              <div class="flex-1">
                <div class="h-1.5 rounded-full bg-[color:var(--criton-border)] overflow-hidden">
                  <div
                    class="h-full jcp-progress transition-[width] duration-100"
                    :style="{ width: progressPct + '%' }"
                  ></div>
                </div>
                <p class="mt-3 text-sm text-[color:var(--criton-text-muted)] font-display italic">
                  Customer calls at 9 PM, books a haircut for tomorrow morning.
                </p>
              </div>
            </div>

            <audio
              ref="audioEl"
              src="/jcpenneysalon-demo.mp3"
              preload="metadata"
              @timeupdate="onTimeUpdate"
              @loadedmetadata="onLoaded"
              @ended="onEnded"
            />
          </div>

          <p class="text-center mt-5 text-xs text-[color:var(--criton-text-dim)] tracking-wider uppercase">
            Recording is illustrative · Names and times are sample
          </p>
        </div>
      </div>
    </section>

    <!-- PILOT (near the top on purpose: the ask comes first) -->
    <section class="py-24 md:py-32 border-t border-[color:var(--criton-border)] bg-[color:var(--criton-surface)]">
      <div class="max-w-5xl mx-auto px-6 lg:px-8">
        <div class="max-w-2xl mb-10">
          <p class="criton-eyebrow mb-4">The proposal</p>
          <h2 class="font-display font-bold text-3xl md:text-5xl leading-tight">
            One salon. <span class="italic text-[color:var(--criton-text-muted)]">Sixty days.</span>
          </h2>
          <p class="text-lg text-[color:var(--criton-text-muted)] mt-5 leading-relaxed">
            Start small, at one location with one salon manager, and decide on real numbers whether it is worth more.
          </p>
        </div>

        <div class="criton-card rounded-lg p-6 md:p-7 mb-8 grid md:grid-cols-[auto_1fr] gap-3 md:gap-8 items-start">
          <p class="criton-eyebrow text-[color:var(--criton-gold)]">Proposed salon</p>
          <p class="text-[color:var(--criton-text-muted)] leading-relaxed">
            <span class="text-[color:var(--criton-text)] font-semibold">JCPenney Salon, Santa Clarita.</span>
            It is Tony's own salon. He is a regular client there, knows the team and can be on site through setup and the pilot.
          </p>
        </div>

        <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-5 mb-10">
          <div v-for="s in pilotSteps" :key="s.when" class="criton-card rounded-lg p-6">
            <p class="criton-eyebrow text-[color:var(--criton-gold)] mb-2">{{ s.when }}</p>
            <h3 class="font-display text-xl font-bold mb-2">{{ s.title }}</h3>
            <p class="text-sm text-[color:var(--criton-text-muted)] leading-relaxed">{{ s.body }}</p>
          </div>
        </div>

        <div class="grid md:grid-cols-2 gap-8">
          <div>
            <p class="criton-eyebrow mb-4">What we need from JCPenney Salon</p>
            <ul class="text-[color:var(--criton-text-muted)] leading-relaxed space-y-2">
              <li v-for="n in pilotNeeds" :key="n">· {{ n }}</li>
            </ul>
          </div>
          <div>
            <p class="criton-eyebrow mb-4">What we measure together</p>
            <div class="flex flex-wrap gap-2">
              <span
                v-for="m in pilotMeasures"
                :key="m"
                class="text-sm border border-[color:var(--criton-border)] rounded-full px-3 py-1.5"
              >{{ m }}</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- EVERYTHING IT DOES -->
    <section class="py-24 md:py-32 border-t border-[color:var(--criton-border)]">
      <div class="max-w-6xl mx-auto px-6 lg:px-8">
        <div class="max-w-2xl mb-14">
          <p class="criton-eyebrow mb-4">Everything it does</p>
          <h2 class="font-display font-bold text-3xl md:text-5xl leading-tight">
            A front desk that never<br />
            <span class="italic text-[color:var(--criton-text-muted)]">lets the phone ring out.</span>
          </h2>
        </div>

        <div class="grid lg:grid-cols-3 gap-8">
          <div v-for="g in capabilityGroups" :key="g.title">
            <h3 class="font-display text-xl font-bold pb-3 mb-2 border-b-2 border-[color:var(--criton-gold)]">{{ g.title }}</h3>
            <div
              v-for="c in g.items"
              :key="c.name"
              class="py-3 border-b border-[color:var(--criton-border)]"
            >
              <p class="font-semibold mb-1">{{ c.name }}</p>
              <p class="text-sm text-[color:var(--criton-text-muted)] leading-relaxed">{{ c.body }}</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- WHAT YOU JUST HEARD -->
    <section class="py-24 md:py-32 border-t border-[color:var(--criton-border)]">
      <div class="max-w-5xl mx-auto px-6 lg:px-8">
        <div class="max-w-2xl mb-14">
          <p class="criton-eyebrow mb-4">What you just heard</p>
          <h2 class="font-display font-bold text-3xl md:text-5xl leading-tight">
            Five beats. <span class="italic text-[color:var(--criton-text-muted)]">Sixty-eight seconds.</span>
          </h2>
        </div>

        <div class="space-y-5">
          <div
            v-for="(b, i) in beats"
            :key="b.label"
            class="criton-card rounded-lg p-6 md:p-7 grid grid-cols-[auto_1fr] gap-5 md:gap-8"
          >
            <div class="flex flex-col items-center gap-3">
              <span class="criton-eyebrow text-[color:var(--criton-gold)]">{{ b.t }}</span>
              <span class="font-mono text-xs text-[color:var(--criton-text-dim)]">
                {{ String(i + 1).padStart(2, '0') }}
              </span>
            </div>
            <div>
              <h3 class="font-display text-xl md:text-2xl font-bold mb-2 leading-tight">
                {{ b.label }}
              </h3>
              <p class="text-[color:var(--criton-text-muted)] leading-relaxed">
                {{ b.body }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- THE BOOKING ARTIFACT -->
    <section class="py-24 md:py-32 border-t border-[color:var(--criton-border)] bg-[color:var(--criton-surface)]">
      <div class="max-w-5xl mx-auto px-6 lg:px-8">
        <div class="max-w-2xl mb-14">
          <p class="criton-eyebrow mb-4">What lands in the salon's schedule</p>
          <h2 class="font-display font-bold text-3xl md:text-5xl leading-tight">
            One call.<br />
            <span class="italic text-[color:var(--criton-text-muted)]">One structured booking.</span>
          </h2>
        </div>

        <div class="rounded-lg overflow-hidden shadow-2xl border border-[color:var(--criton-border-bright)]">
          <div class="bg-white text-[#111] p-8 md:p-12 font-sans text-sm md:text-[15px] leading-[1.55]">

            <div class="flex items-end justify-between border-b-2 border-black pb-4 mb-6">
              <div>
                <div class="font-bold text-[15px] tracking-wide">JCPENNEY &nbsp;·&nbsp; SALON BOOKING</div>
                <div class="text-[10px] uppercase tracking-[1.5px] text-gray-600 mt-1">
                  Booking record — Voice intake (after-hours)
                </div>
              </div>
              <div class="font-mono text-[10px] text-gray-600 text-right leading-relaxed">
                Booking ID: BKG-20260507-0930-JR<br />
                Captured: 2026-05-06 21:08:22 PT<br />
                Source: voice_booking_line
              </div>
            </div>

            <h3 class="text-[18px] font-semibold mb-6">Appointment Booking</h3>

            <div class="mb-6">
              <div class="text-[10px] uppercase tracking-[1.5px] text-gray-600 border-b border-gray-200 pb-1 mb-3 font-semibold">Customer</div>
              <div class="grid grid-cols-[180px_1fr] gap-y-2 gap-x-4 text-[14px]">
                <div class="text-gray-600">Name</div><div>Joseph Rodriguez</div>
                <div class="text-gray-600">Phone</div><div class="font-mono">(818) 555-0142</div>
                <div class="text-gray-600">SMS opt-in</div><div>Confirmed at intake</div>
              </div>
            </div>

            <div class="mb-6">
              <div class="text-[10px] uppercase tracking-[1.5px] text-gray-600 border-b border-gray-200 pb-1 mb-3 font-semibold">Appointment</div>
              <div class="grid grid-cols-[180px_1fr] gap-y-2 gap-x-4 text-[14px]">
                <div class="text-gray-600">Service</div><div>Haircut</div>
                <div class="text-gray-600">Date</div><div class="font-mono">2026-05-07 (Thursday)</div>
                <div class="text-gray-600">Time</div><div class="font-mono">9:30 AM</div>
                <div class="text-gray-600">Stylist</div><div>Auto-assigned at store</div>
                <div class="text-gray-600">Location</div><div>JCPenney Salon, Santa Clarita</div>
              </div>
            </div>

            <div class="mb-6">
              <div class="text-[10px] uppercase tracking-[1.5px] text-gray-600 border-b border-gray-200 pb-1 mb-3 font-semibold">Call Record</div>
              <div class="grid grid-cols-[180px_1fr] gap-y-2 gap-x-4 text-[14px]">
                <div class="text-gray-600">Inbound at</div><div class="font-mono">2026-05-06 21:07:14 PT</div>
                <div class="text-gray-600">Recording consent</div><div>Confirmed at 0:08</div>
                <div class="text-gray-600">Call duration</div><div class="font-mono">68 seconds</div>
                <div class="text-gray-600">Outcome</div><div>Booking captured · SMS confirmation sent</div>
                <div class="text-gray-600">After-hours flag</div><div>Yes — outside store hours</div>
              </div>
            </div>

            <div class="mb-2">
              <div class="text-[10px] uppercase tracking-[1.5px] text-gray-600 border-b border-gray-200 pb-1 mb-3 font-semibold">System Output</div>
              <div class="grid grid-cols-1 md:grid-cols-2 gap-x-6 text-[13px]">
                <div class="flex justify-between border-b border-dotted border-gray-200 py-1"><span class="text-gray-600">Added to the salon schedule</span><span class="text-green-700 font-bold">✓</span></div>
                <div class="flex justify-between border-b border-dotted border-gray-200 py-1"><span class="text-gray-600">SMS confirmation sent</span><span class="text-green-700 font-bold">✓</span></div>
                <div class="flex justify-between border-b border-dotted border-gray-200 py-1"><span class="text-gray-600">Calendar slot held</span><span class="text-green-700 font-bold">✓</span></div>
                <div class="flex justify-between border-b border-dotted border-gray-200 py-1"><span class="text-gray-600">Stylist roster updated</span><span class="text-green-700 font-bold">✓</span></div>
                <div class="flex justify-between border-b border-dotted border-gray-200 py-1"><span class="text-gray-600">Audio recording on file</span><span class="font-mono">conv_ID</span></div>
                <div class="flex justify-between border-b border-dotted border-gray-200 py-1"><span class="text-gray-600">Time-from-call-to-booking</span><span class="font-mono">&lt; 1 sec</span></div>
              </div>
            </div>

            <div class="mt-6 pt-4 border-t border-gray-200 text-[10px] text-gray-500 font-mono">
              Sample / illustrative booking record. Names and store assignments fictional.
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- WHAT THE PILOT PROVES -->
    <section class="py-24 md:py-32 border-t border-[color:var(--criton-border)]">
      <div class="max-w-5xl mx-auto px-6 lg:px-8">
        <div class="max-w-2xl mb-14">
          <p class="criton-eyebrow mb-4">What the pilot proves</p>
          <h2 class="font-display font-bold text-3xl md:text-5xl leading-tight">
            Real numbers from one salon<br />
            <span class="italic criton-accent">before anything bigger.</span>
          </h2>
        </div>

        <div class="grid md:grid-cols-3 gap-5">
          <div v-for="p in proofPoints" :key="p.title" class="criton-card rounded-lg p-7">
            <h3 class="font-display text-xl font-bold mb-3 leading-tight">{{ p.title }}</h3>
            <p class="text-[color:var(--criton-text-muted)] leading-relaxed">{{ p.body }}</p>
          </div>
        </div>

        <p class="text-sm text-[color:var(--criton-text-dim)] mt-6 leading-relaxed max-w-2xl">
          We'd rather show you one salon's measured results than estimate a network-wide number.
          If the pilot holds up, the same measurements make the case for the next salons.
        </p>
      </div>
    </section>

    <!-- WHY THIS WORKS -->
    <section class="py-24 md:py-32 border-t border-[color:var(--criton-border)] bg-[color:var(--criton-surface)]">
      <div class="max-w-6xl mx-auto px-6 lg:px-8">
        <div class="max-w-2xl mb-14">
          <p class="criton-eyebrow mb-4">Why this works for retail salons</p>
          <h2 class="font-display font-bold text-3xl md:text-5xl leading-tight">
            Built for the calls<br />
            <span class="italic text-[color:var(--criton-text-muted)]">your team can't take.</span>
          </h2>
        </div>

        <div class="grid sm:grid-cols-2 gap-5">
          <div
            v-for="v in valueProps"
            :key="v.title"
            class="criton-card rounded-lg p-7 md:p-8"
          >
            <div class="w-10 h-10 rounded-md bg-[color:var(--criton-surface-2)] border border-[color:var(--criton-border)] flex items-center justify-center mb-6">
              <i :class="[v.icon, 'text-lg text-[color:var(--criton-gold)]']"></i>
            </div>
            <h3 class="font-display text-xl md:text-2xl font-bold mb-3 leading-tight">{{ v.title }}</h3>
            <p class="text-[color:var(--criton-text-muted)] leading-relaxed">{{ v.body }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- CTA -->
    <section class="py-24 md:py-32 border-t border-[color:var(--criton-border)] criton-hero-bg">
      <div class="max-w-3xl mx-auto px-6 lg:px-8 text-center">
        <h2 class="font-display font-bold text-3xl md:text-5xl leading-tight mb-7">
          Start with one salon<br />
          <span class="italic criton-accent">and see the numbers.</span>
        </h2>
        <p class="text-lg text-[color:var(--criton-text-muted)] max-w-xl mx-auto mb-10 leading-relaxed">
          Built by Criton in Los Angeles. We build voice assistants that answer
          the phone, book appointments and follow up by text for service businesses.
        </p>
        <a
          href="mailto:tvazquez@criton.ai?subject=JCPenney%20Salon%20pilot"
          class="criton-btn-primary"
        >
          Talk about a pilot at one salon
          <i class="pi pi-arrow-right text-xs"></i>
        </a>
        <p class="mt-6 text-sm text-[color:var(--criton-text-dim)]">
          Or reply to the message that brought you here.
        </p>
      </div>
    </section>

  </div>
</template>

<style>
/* JCPenney's own colors for this proposal (from jcpenney.com: red #E71324,
   near-black #202020, slate #384048) on a warm cream ground, so the page reads as made for them.
   Scoped to this page; the rest of criton.ai keeps the Criton palette. */
.jcp-theme {
  --criton-bg: #f7f1e6;
  --criton-surface: #efe5d3;
  --criton-surface-2: #e7dbc6;
  --criton-border: #e0d3bc;
  --criton-border-bright: #cdbd9f;
  --criton-text: #202020;
  --criton-text-muted: #384048;
  --criton-text-dim: #6b6458;
  --criton-gold: #e71324;
  --criton-gold-bright: #e71324;
}
.jcp-theme .criton-card { background-color: #fffcf6; }
.jcp-theme .criton-accent { background: none; color: #e71324; }
.jcp-theme .criton-hero-bg {
  background-image:
    radial-gradient(ellipse 70% 60% at 50% 0%, rgba(231, 19, 36, 0.06) 0%, transparent 60%),
    radial-gradient(circle, rgba(56, 64, 72, 0.10) 1px, transparent 1px);
}
.jcp-theme .criton-card:hover { box-shadow: 0 20px 40px -24px rgba(32, 32, 32, 0.25); }
.jcp-theme .criton-pill { background: rgba(231, 19, 36, 0.06); border-color: rgba(231, 19, 36, 0.3); }
.jcp-theme .criton-pill::before { box-shadow: none; }
.jcp-theme .criton-btn-primary { background: #e71324; color: #ffffff; border-color: #e71324; }
.jcp-theme .criton-btn-primary:hover { background: #c80f1e; box-shadow: 0 12px 28px -10px rgba(231, 19, 36, 0.5); }
.jcp-theme .jcp-play { background: #e71324; color: #ffffff; }
.jcp-theme .jcp-progress { background: #e71324; }
</style>
