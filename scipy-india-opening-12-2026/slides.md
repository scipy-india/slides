---
theme: seriph
title: Welcome to SciPy India 2026
info: Opening slides for SciPy India 2026, Indian Institute of Technology Madras, Chennai, Tamil Nadu, India.
routerMode: hash
colorSchema: light
aspectRatio: 16/9
canvasWidth: 980
drawings:
  persist: false
transition: slide-left
mdc: true
fonts:
  sans: Lato
  serif: Lato
  mono: Fira Code
  weights: '400,700,900'
layout: default
logo: false
class: cover-slide
---

<div class="absolute inset-0 grid grid-cols-[1.15fr_1fr] items-center px-14 pb-6">
  <div>
    <h1 class="!text-[3.4rem] !leading-[1.05]">Welcome to<br>SciPy India 2026</h1>
    <p class="font-bold text-[1.4rem] !mt-7 !mb-0 text-[#0f172a]">19 and 20 December 2026</p>
    <p class="font-bold text-[1.2rem] !mt-1 !mb-0 muted leading-snug">Indian Institute of Technology Madras,<br>Chennai, Tamil Nadu, India</p>
    <p class="text-[1.4rem] font-bold !mt-4 !mb-0"><a href="https://scipy.in/2026">scipy.in/2026</a></p>
    <div class="waiting">
      <span class="pulse"></span>
      <p>We'll start in a few minutes. Grab a seat (the front rows are friendlier than they look) and say hello on <b>zulip.scipy.in</b> while you wait.</p>
    </div>
  </div>
  <div class="relative w-[330px] h-[330px] justify-self-center">
    <Orbit />
    <img src="/logos/scipy-india-mark.png" alt="SciPy India logo" class="absolute inset-[42px] w-[246px] h-[246px]" />
    <div class="edition"><div><b>14th</b><span>edition</span></div></div>
  </div>
</div>


<!--
Loops while people walk in.

Once the room fills up: good morning, and welcome to SciPy India 2026. I'm Srihari, this is Agriya. Thanks for coming in early on a Sunday.
-->

---
layout: brand
logo: false
transition: fade
---

<div class="past-strip">
  <img src="/past/past-1.jpg" alt="" />
  <img src="/past/past-2.jpg" alt="" />
  <img src="/past/past-4.jpg" alt="" />
  <img src="/past/past-5.jpg" alt="" />
  <img src="/past/past-7.jpg" alt="" />
</div>

<div class="absolute left-[2.6rem] right-[2.6rem] top-[52%]">
  <h1 class="!text-[3.4rem] !leading-none">It's been a while.</h1>
  <p class="text-[1.45rem] text-white !mt-5 !mb-0 leading-snug">This is our first SciPy India since 2021,<br>and we're starting it back up here at IIT Madras!</p>
  <p class="text-[1.1rem] text-[#e6f0f8] !mt-3 !mb-0">Earlier editions ran at IIT Bombay and a few other places.</p>
</div>

<!--
First SciPy India since 2021. The photos are from earlier editions.

We're starting it back up here, our first time at IIT Madras and in Chennai.
-->

---

# How we got here

<div class="road">
  <div class="road-line"></div>
  <div class="road-next"></div>
  <svg class="founder-tie" :class="{ off: $clicks >= 1 }" viewBox="0 0 67 37" aria-hidden="true"><path d="M5 35 L64 4" /></svg>
  <div class="founder" :class="{ pinned: $clicks >= 1 }">
    <p class="founder-top">The first SciPy India, in 2009, was co-chaired by</p>
    <div class="chairs">
      <div class="chair">
        <img src="/team/prabhu-ramachandran.jpg" alt="Dr. Prabhu Ramachandran" />
        <div><b>Dr. Prabhu Ramachandran</b><span>Aerospace Engineering and FOSSEE, IIT Bombay</span></div>
      </div>
      <div class="chair">
        <img src="/founders/jarrod-millman.jpg" alt="Jarrod Millman" />
        <div><b>Jarrod Millman</b><span>UC Berkeley and Scientific Python</span></div>
      </div>
    </div>
    <p class="founder-more">Organised by the FOSSEE team at IIT Bombay, Vimal Joseph and SPACE-Kerala, Kerala State IT Mission, and SIG-FOSS of CSI</p>
  </div>
  <div class="walker" :class="{ arrived: $clicks >= 4 }" :style="{ left: [10, 183, 322, 471, 624][Math.min($clicks, 4)] + 'px' }">
    <b>We're here!</b>
    <span :key="$clicks" class="i-material-symbols-directions-walk-rounded"></span>
    <svg viewBox="0 0 24 30" aria-hidden="true"><path d="M12 2 C7 10 17 14 12 26 M6 20 L12 27 L18 20" /></svg>
  </div>
  <div class="stops">
    <div class="stop">
      <span class="dot"></span>
      <p class="year">2009</p>
      <h3>Thiruvananthapuram</h3>
      <p>The first SciPy India</p>
    </div>
    <div class="stop" v-click>
      <span class="dot"></span>
      <p class="year">2010</p>
      <h3>Hyderabad</h3>
      <p>ISB and IIIT Hyderabad</p>
    </div>
    <div class="stop" v-click>
      <span class="dot"></span>
      <p class="year">2011 to 2021</p>
      <h3>IIT Bombay</h3>
      <p><em>Online in 2020</em></p>
    </div>
    <div class="stop" v-click>
      <span class="dot"></span>
      <p class="year">2025</p>
      <h3>Starting again</h3>
      <p>Community calls and an IndiaFOSS devroom</p>
    </div>
    <div class="stop here-card" v-click>
      <span class="dot"></span>
      <p class="year">2026</p>
      <h3>IIT Madras</h3>
      <p>Our first time in Chennai!</p>
    </div>
    <div class="stop next" v-click>
      <span class="dot"></span>
      <p class="year">2027</p>
      <h3>See you next year!</h3>
    </div>
  </div>
</div>

<p class="archive">Websites of all the past editions: <b>scipy.in/past-editions</b></p>

<!--
Started in 2009 in Thiruvananthapuram. Dr. Prabhu Ramachandran of IIT Bombay and Jarrod Millman of UC Berkeley co-chaired it, with the FOSSEE team, Vimal Joseph and SPACE-Kerala, Kerala State IT Mission, and SIG-FOSS of CSI.

[click] 2010 in Hyderabad, at ISB and IIIT Hyderabad.

[click] IIT Bombay after that, until 2021. 2020 was online.

[click] Last year: community calls, and a FOSS in Science devroom at IndiaFOSS.

[click] And now, IIT Madras.

[click] And we'll be back next year. If you'd like to host us, come find us today.

Archive of past editions: scipy.in/past-editions.
-->

---
clicks: 2
---

# Is this your first SciPy?

<div class="first-timers">
  <b :class="{ on: $clicks === 1 }">Let's see those hands!</b>
  <p :class="{ on: $clicks >= 2 }"><b>Welcome!</b> Look around, and say hi to someone new today.</p>
</div>

<ShowOfHands :step="$clicks" />

<!--
Quick show of hands: is this your first SciPy?

[click] Let's see those hands, nice and high. Give it a few seconds and look around the room.

[click] Welcome, we're really glad you came. If you've been to one before, say hello to someone with their hand up.
-->

---

# Part of a global SciPy family

<div class="grid grid-cols-[1fr_1.05fr] gap-6 mt-9">
  <div class="card strong !p-7 flex flex-col justify-center">
    <p class="kicker">SciPy India</p>
    <h3 class="!text-[1.65rem] !mt-2 !leading-tight">Scientific computing with open source, in India</h3>
    <p class="!text-[1.15rem] !mt-4 !leading-relaxed">For people who do research with code, and people who build the tools research runs on.</p>
  </div>
  <Stagger>
  <div class="flex flex-col gap-3">
    <div class="sib st" style="--i:0"><span class="i-material-symbols-public"></span><b>SciPy</b><span>United States</span></div>
    <div class="sib st" style="--i:1"><span class="i-material-symbols-public"></span><b>EuroSciPy</b><span>Europe</span></div>
    <div class="sib st" style="--i:2"><span class="i-material-symbols-public"></span><b>PyData</b><span>Cities worldwide</span></div>
    <p class="sib-quiet st" style="--i:3">Also SciPy Japan and SciPy Latam</p>
  </div>
  </Stagger>
</div>


<!--
SciPy in the US, EuroSciPy, PyData events. SciPy Japan and SciPy Latam too.

SciPy India: people who do research with code, and people who build the tools it runs on.
-->

---

# Who's in the room

<Stagger class="who mt-7">
  <div>
    <div class="who-big st" style="--i:0"><CountUp :to="240" />+</div>
    <div class="kicker st" style="--i:1">People this weekend</div>
    <div class="who-legend">
      <div class="lg st" style="--i:2"><i style="background:#005994"></i><span>Students</span></div>
      <div class="lg st" style="--i:3"><i style="background:#f0a020"></i><span>Engineers and developers</span></div>
      <div class="lg st" style="--i:4"><i style="background:#5aa9e6"></i><span>PhD and MS scholars</span></div>
      <div class="lg st" style="--i:5"><i style="background:#d9534f"></i><span>Founders and maintainers</span></div>
      <div class="lg st" style="--i:6"><i style="background:#0f9d8a"></i><span>Researchers and faculty</span></div>
    </div>
  </div>
  <Waffle :cols="15" :groups="[{ label: 'Students', count: 45, color: '#005994' }, { label: 'Engineers and developers', count: 26, color: '#f0a020' }, { label: 'PhD and MS scholars', count: 18, color: '#5aa9e6' }, { label: 'Founders and maintainers', count: 16, color: '#d9534f' }, { label: 'Researchers and faculty', count: 15, color: '#0f9d8a' }]" />
</Stagger>

<!--
We're expecting more than 240 people this weekend.

Students are the biggest group, then engineers and developers. Lots of PhD scholars and researchers too.
-->

---

# Where people are<br>joining us from

<div class="from-bars">
  <span style="width:100%;background:#005994">IIT Madras</span>
  <span style="width:85%;background:#2f86c6">Other colleges</span>
  <span style="width:73%;background:#b45309">Companies</span>
  <span style="width:46%;background:#0b7a6b">Open source, labs</span>
</div>

<p class="from-more">and many more...</p>

<LogoCloud />

<!--
About a third of us are from IIT Madras, and about as many from other colleges across the country. The rest are from companies, open source projects, and research labs.

A few have come a long way: CERN, Osaka, Galway, Radboud, Tribhuvan.

Colours in the cloud match the bars.
-->

---

# Campus navigation

<div class="grid grid-cols-2 gap-5 mt-6">
  <div class="card !p-0 overflow-hidden">
    <img src="/venue/physics.jpg" alt="Department of Physics, IIT Madras" class="w-full h-[9.2rem] object-cover" />
    <div class="px-5 py-3.5">
      <p class="kicker">Saturday 19 December</p>
      <h3 class="!mt-1">Department of Physics</h3>
      <p>Workshops in classrooms HSB 210, 226 and 310</p>
    </div>
  </div>
  <div class="card !p-0 overflow-hidden">
    <img src="/venue/icsr.jpg" alt="IC&SR Building, IIT Madras" class="w-full h-[9.2rem] object-cover" />
    <div class="px-5 py-3.5">
      <p class="kicker">Today, Sunday 20 December</p>
      <h3 class="!mt-1">IC&SR Building</h3>
      <p>T.T. Jagannathan and A.M.M. Arunachalam auditoriums</p>
    </div>
  </div>
</div>

<div class="bus mt-4">
  <span class="i-material-symbols-directions-bus"></span>
  <div>
    <p>Take the campus bus, a taxi, or an auto. The bus runs every 15 to 20 minutes from the main gate.</p>
    <p class="sub">See where the buses and e-carts are right now: <b><a href="https://mm.themint.space/">mm.themint.space</a></b>, on the web or as an app.</p>
  </div>
  <img src="/qr/campus-bus.svg" alt="QR code for the live campus bus map at mm.themint.space" />
</div>

<!--
Workshops were at Physics yesterday. Today everything is here in IC&SR, both auditoriums.

Going back to the main gate later? Take the campus bus, every 15 to 20 minutes, or a taxi or an auto. Scan the QR for the live map of buses and e-carts.
-->

---

# Saturday's workshops

<div class="wsg">
  <span class="rm" style="grid-column:2">Room 210</span><span class="rm" style="grid-column:3">Room 310</span><span class="rm" style="grid-column:4">Room 226</span>
  <span class="hr" style="grid-row:2">09:00</span>
  <span class="hr" style="grid-row:4">10:00</span>
  <span class="hr" style="grid-row:6">11:00</span>
  <span class="hr" style="grid-row:8">12:00</span>
  <span class="hr" style="grid-row:10">13:00</span>
  <span class="hr" style="grid-row:12">14:00</span>
  <span class="hr" style="grid-row:14">15:00</span>
  <span class="hr" style="grid-row:16">16:00</span>
  <div class="slot invited" style="grid-row:2/span 6;grid-column:2;--c:#00406b"><div class="slot-t"><b>09:00</b><span>3h</span></div><div class="slot-b"><p class="kicker">Invited workshop, part 1</p><h3>Microwave Image Processing: Exploring realms of Earth through the lens of SAR Images, from Sentinel-1 to NISAR</h3></div></div>
  <div class="brk" style="grid-row:8/span 2;grid-column:2">Lunch</div>
  <div class="slot invited" style="grid-row:10/span 5;grid-column:2;--c:#00406b"><div class="slot-t"><b>13:00</b><span>2h 30m</span></div><div class="slot-b"><p class="kicker">Part 2</p><h3>With the Alaska Satellite Facility</h3><p>Shubham Sharma, Julia White, Alex Lewandowski</p></div></div>
  <div class="slot" style="grid-row:2/span 6;grid-column:3;--c:#9456db"><div class="slot-t"><b>09:00</b><span>3h</span></div><div class="slot-b"><h3>Asking "What If?": Hands-on Causal Analysis with pgmpy</h3><p>Ankur Ankan</p></div></div>
  <div class="brk" style="grid-row:8/span 2;grid-column:3">Lunch</div>
  <div class="slot" style="grid-row:10/span 6;grid-column:3;--c:#c0268f"><div class="slot-t"><b>13:00</b><span>3h</span></div><div class="slot-b"><h3>From Sliders to Custom Widgets: Interactive Science in Jupyter</h3><p>Darshan Kumar Paudyal, Anuj Kumar Singh</p></div></div>
  <div class="slot" style="grid-row:3/span 6;grid-column:4;--c:#9456db"><div class="slot-t"><b>09:30</b><span>3h</span></div><div class="slot-b"><h3>Using LoRA-Tuned Teachers to Create Training Data for Edge-Ready Models</h3><p>Vivek Mittal, Karan Singh</p></div></div>
  <div class="brk" style="grid-row:9/span 2;grid-column:4">Lunch</div>
  <div class="slot" style="grid-row:11/span 6;grid-column:4;--c:#2c75d2"><div class="slot-t"><b>13:30</b><span>3h</span></div><div class="slot-b"><h3>Build, Automate &amp; Secure: IoT with CircuitPython</h3><p>Gajendra Deshpande, Prakash Karekar</p></div></div>
</div>

<!--
Five workshops yesterday, in three rooms at Physics.

The invited one, with the Alaska Satellite Facility, ran in two parts: SAR basics and Sentinel-1 before lunch, NISAR after.

Thank you to all the instructors!
-->

---

# Today's keynotes, all in this hall

<Stagger>
<div class="grid grid-cols-3 gap-4 mt-6">
  <div class="card keynote st" style="--i:0">
    <p class="time">09:15</p>
    <img src="/keynotes/dharhas-pothina.jpg" alt="Dharhas Pothina" />
    <h3>Dharhas Pothina</h3>
    <p class="role">CTO, OpenTeams</p>
    <p class="talk">18 years of SciPy: Building Trust, Community, and Open Source in the Age of AI</p>
  </div>
  <div class="card keynote st" style="--i:1">
    <p class="time">11:55</p>
    <img src="/keynotes/usha-rengaraju.jpg" alt="Usha Rengaraju" />
    <h3>Usha Rengaraju</h3>
    <p class="role">AI Engineer, Kaggle Grandmaster, and Google Developer Expert in JAX</p>
    <p class="talk">Beyond Deep Learning: JAX as a Scientific Computing Engine</p>
  </div>
  <div class="card keynote st" style="--i:2">
    <p class="time">13:30</p>
    <img src="/keynotes/venkatesh-raghavan.jpg" alt="Venkatesh Raghavan" />
    <h3>Venkatesh Raghavan</h3>
    <p class="role">Professor Emeritus, Osaka Metropolitan University</p>
    <p class="talk">Towards Predictive Geoinformatics: SciPy-FOSS4G Synergies</p>
  </div>
</div>
</Stagger>


<!--
All three keynotes are here in TTJ.

09:15, Dharhas Pothina: 18 years of SciPy.
11:55, Usha Rengaraju: JAX beyond deep learning.
13:30, Venkatesh Raghavan: SciPy and FOSS4G for geoinformatics.
-->

---
layout: center
---

<h1 class="text-center">The weekend in numbers</h1>

<div class="nums mt-8 w-[52rem]">
  <div class="num strong"><CountUp :to="34" /><span>speakers and instructors</span></div>
  <div class="num"><CountUp :to="16" :delay="100" /><span>talks, in two tracks</span></div>
  <div class="num"><CountUp :to="5" :delay="200" /><span>workshops, in three rooms</span></div>
  <div class="num strong"><CountUp :to="3" :delay="300" /><span>keynotes</span></div>
  <div class="num"><CountUp :to="7" :delay="400" /><span>posters</span></div>
</div>


<!--
34 speakers and instructors. 16 talks in two tracks, 5 workshops, 3 keynotes, 7 posters.
-->

---
class: sched-slide
---

# Morning agenda

<div class="sched mt-4">
  <span class="rm">T.T. Jagannathan Auditorium (Hall 1)</span><span class="rm two">A.M.M. Arunachalam Auditorium (Hall 2)</span>
  <div class="slot wide" style="--c:#7c4dbd"><div class="slot-t"><b>09:15</b></div><div class="slot-b"><h3>Dharhas Pothina: <span>18 years of SciPy</span></h3><em>Keynote, in TTJ</em></div></div>
  <div class="brk wide"><b>10:00</b>Tea and coffee</div>
  <div class="slot" style="--c:#005994"><div class="slot-t"><b>10:10</b><span>30 min</span></div><div class="slot-b"><h3>Bridging Variational Priors and Deep Networks</h3><p>G Pavithra</p></div></div>
  <div class="slot" style="--c:#0b7a6b"><div class="slot-t"><b>10:10</b><span>30 min</span></div><div class="slot-b"><h3>cppjit: Accelerating Python using C++</h3><p>Vipul Cariappa, Aaron Jomy</p></div></div>
  <div class="slot" style="--c:#005994"><div class="slot-t"><b>10:45</b><span>30 min</span></div><div class="slot-b"><h3>Inside NumPy's np.bitwise_count</h3><p>Ganesh Kathiresan</p></div></div>
  <div class="slot" style="--c:#0b7a6b"><div class="slot-t"><b>10:45</b><span>30 min</span></div><div class="slot-b"><h3>Train in Your Tab</h3><p>Anutosh Bhat</p></div></div>
  <div class="slot" style="--c:#005994"><div class="slot-t"><b>11:20</b><span>30 min</span></div><div class="slot-b"><h3>Research behind the walls</h3><p>Dr. Lakshmanan Nataraj, Sahas Vivek</p></div></div>
  <div class="slot" style="--c:#0b7a6b"><div class="slot-t"><b>11:20</b><span>30 min</span></div><div class="slot-b"><h3>What Do Neural Networks Learn About Fluid Flow?</h3><p>Abel George Abraham</p></div></div>
  <div class="slot wide" style="--c:#7c4dbd"><div class="slot-t"><b>11:55</b></div><div class="slot-b"><h3>Usha Rengaraju: <span>Beyond Deep Learning</span></h3><em>Keynote, in TTJ</em></div></div>
  <div class="brk wide"><b>12:40</b>Group picture, then lunch</div>
</div>

<!--
Dharhas opens in this hall, then tea.

Three talks in each hall, and everyone's back here for Usha's keynote.

Group picture at 12:40, and then lunch.
-->

---
class: sched-slide
---

# Afternoon agenda

<div class="sched tight mt-3">
  <span class="rm">T.T. Jagannathan Auditorium (Hall 1)</span><span class="rm two">A.M.M. Arunachalam Auditorium (Hall 2)</span>
  <div class="slot wide" style="--c:#7c4dbd"><div class="slot-t"><b>13:30</b></div><div class="slot-b"><h3>Venkatesh Raghavan: <span>Towards Predictive Geoinformatics</span></h3><em>Keynote, in TTJ</em></div></div>
  <div class="slot" style="--c:#005994"><div class="slot-t"><b>14:20</b><span>30 min</span></div><div class="slot-b"><h3>National surveys of India for one and all</h3><p>Saket Choudhary</p></div></div>
  <div class="slot" style="--c:#0b7a6b"><div class="slot-t"><b>14:20</b><span>30 min</span></div><div class="slot-b"><h3>wgblas: A BLAS library on WebGPU</h3><p>Manit Roy</p></div></div>
  <div class="slot" style="--c:#005994"><div class="slot-t"><b>14:55</b><span>30 min</span></div><div class="slot-b"><h3>Mirror, Mirror on the Wall, Who Wrote This Text After All</h3><p>Stuti Jain, Palak Jain</p></div></div>
  <div class="slot" style="--c:#0b7a6b"><div class="slot-t"><b>14:55</b><span>30 min</span></div><div class="slot-b"><h3>Lazy Is Fast</h3><p>Sharat Gujamagadi</p></div></div>
  <div class="slot" style="--c:#005994"><div class="slot-t"><b>15:30</b><span>30 min</span></div><div class="slot-b"><h3>Beyond the First Minimum</h3><p>Anoop Ayyappan</p></div></div>
  <div class="slot" style="--c:#0b7a6b"><div class="slot-t"><b>15:30</b><span>30 min</span></div><div class="slot-b"><h3>eSim: Open-Source Electronic Design Automation with Python and SciPy</h3><p>Sumanto Kar, Varadharam R S</p></div></div>
  <div class="brk wide"><b>16:00</b>Tea and coffee</div>
  <div class="slot" style="--c:#005994"><div class="slot-t"><b>16:10</b><span>30 min</span></div><div class="slot-b"><h3>Compiling Guardrails</h3><p>Aheli Poddar, Arkadip Maitra</p></div></div>
  <div class="slot" style="--c:#0b7a6b"><div class="slot-t"><b>16:10</b><span>30 min</span></div><div class="slot-b"><h3>Aboard the Ship of Theseus</h3><p>Agriya Khetarpal</p></div></div>
  <div class="slot" style="--c:#005994"><div class="slot-t"><b>16:45</b><span>30 min</span></div><div class="slot-b"><h3>NumPy-QuadDType: A cross-platform 128-bit floating point data-type for NumPy</h3><p>Swayam Singh</p></div></div>
  <div class="slot" style="--c:#0b7a6b"><div class="slot-t"><b>16:45</b><span>30 min</span></div><div class="slot-b"><h3>Rethinking Scientific Computing with Python at Scale</h3><p>Gautam Ahuja</p></div></div>
  <div class="brk wide"><b>17:15</b>Closing remarks, then posters at 17:30</div>
</div>

<!--
Venkatesh's keynote here after lunch, then five talks in each hall with tea in between.

We close in this hall at 17:15, and posters are right after.

Abstracts are on the schedule page.
-->

---

# Posters

<div class="stand" aria-hidden="true"><i></i><i></i></div>
<div class="crowd" aria-hidden="true"><span class="i-material-symbols-man-rounded"></span></div>

<Stagger>
<div class="board">
  <div class="st" style="--i:0"><div class="sheet" style="--c:#005994"><h3>Train the readout: reservoir computing for scientific time series</h3><p>Saswat Susmoy</p></div></div>
  <div class="st" style="--i:1"><div class="sheet" style="--c:#0b7a6b"><h3>Graph Neural Networks for High-Resolution Weather Prediction: Inside Neural-LAM</h3><p>GiGi Koneti</p></div></div>
  <div class="st" style="--i:2"><div class="sheet" style="--c:#b45309"><h3>Exploring Inference-Time Techniques for Child Speech Recognition</h3><p>Piyush Panwar, Anup Sharma</p></div></div>
  <div class="st" style="--i:3"><div class="sheet" style="--c:#b83280"><h3>Rutuja: An R Package for Climate and Health Modelling</h3><p>Neegar Naushaba Iqbal</p></div></div>
  <div class="st" style="--i:4"><div class="sheet" style="--c:#7c4dbd"><h3>Typing napari: from Any to certainty</h3><p>Aniket Singh Yadav</p></div></div>
  <div class="st" style="--i:5"><div class="sheet" style="--c:#00406b"><h3>Megawatts and Magnitudes: What Orbital AI Data Centres Cost</h3><p>Ahanaf Aziz</p></div></div>
  <div class="st" style="--i:6"><div class="sheet" style="--c:#2c75d2"><h3>Testing Topological Claims in Single-Cell Perturbation Data</h3><p>Aryaman Bahl, Tanisha Pal</p></div></div>
  <div class="st" style="--i:7"><div class="meet"><b>17:30 to 18:15</b><p>Meet the authors in the poster area, next to the halls. The posters are up all day.</p></div></div>
</div>
</Stagger>

<!--
Seven posters, up all day in the poster area next to the halls.

The authors are at their posters from 17:30 to 18:15.
-->

---

# Help and Wi-Fi

<div class="grid grid-cols-[1fr_1.35fr] gap-5 mt-9">
  <div class="card !p-7 flex flex-col justify-center">
    <div class="icon i-material-symbols-person-pin-circle !text-[2.4rem]"></div>
    <h3 class="!text-[1.5rem] !leading-tight">Need a hand?</h3>
    <p class="!text-[1.15rem] !mt-3">Find a volunteer at the front desk in the foyer, or inside either auditorium. Most of today happens in this building, so someone's usually close by.</p>
  </div>
  <div class="card strong !p-7 flex items-center justify-between gap-5">
    <div>
      <div class="flex items-center gap-3"><div class="i-material-symbols-wifi text-[2.4rem]"></div><h3 class="!text-[1.7rem] !m-0">Wi-Fi</h3></div>
      <p class="kicker !mt-6 !mb-0">Username</p>
      <p class="!text-[2.6rem] !text-white !font-black !leading-tight !mt-1">ttj</p>
      <p class="kicker !mt-5 !mb-0">Password</p>
      <p class="!text-[2.6rem] !text-white !font-black !leading-tight !mt-1">zi892h</p>
    </div>
  </div>
</div>

<!--
Need a hand? Volunteers are at the front desk in the foyer and inside both auditoriums.

Wi-Fi: say which network to pick, then the username and password.
-->

---
class: coc-slide
transition: fade
---

<div class="coc">
  <p class="kicker">Code of conduct</p>
  <h1><span v-mark.underline="{ at: 1, color: '#f0a020', strokeWidth: 4 }">Be kind.</span></h1>
  <p>Our code of conduct applies to everyone here, organisers included.<br><b>scipy.in/2026/coc</b></p>
  <p v-click="1">Something not right? Talk to any organiser or volunteer, or email <b>info@scipy.in</b>.</p>
</div>

<!--
Applies to everyone here, organisers included. scipy.in/2026/coc.

[click] If something isn't right, find any organiser or volunteer, or write to info@scipy.in.
-->

---

# Feedback, and where to find us

<div class="grid grid-cols-[auto_1fr] gap-8 mt-8 items-center">
  <div class="qr-slot">
    <img src="/qr/feedback.svg" alt="QR code for the feedback form" class="w-full h-full" />
  </div>
  <div>
    <p class="kicker">Feedback form</p>
    <p class="text-[1.5rem] font-bold text-[#0f172a] !mt-1 !mb-0 leading-snug">Scan it now, keep the tab open, and fill it in before you leave.</p>
    <p class="!mt-2 !mb-0"><a href="https://form.jotform.com/263483353184057" class="text-[1.1rem]">form.jotform.com/263483353184057</a></p>
    <div class="zulip mt-6">
      <span class="i-simple-icons-zulip"></span>
      <div><b>#2026 Conference on zulip.scipy.in</b><span>Our channel for this weekend. Drop your messages and questions there.</span></div>
    </div>
    <div class="socials mt-4">
      <span><i class="i-simple-icons-bluesky"></i>scipy.in</span>
      <span><i class="i-simple-icons-mastodon"></i>@scipyindia@fosstodon.org</span>
      <span><i class="i-simple-icons-linkedin"></i>scipyindia</span>
      <span><i class="i-simple-icons-youtube"></i>@scipy-india</span>
      <span><i class="i-simple-icons-github"></i>scipy-india</span>
    </div>
  </div>
</div>

<!--
Feedback form: scan it now, fill it in at the end of the day.

Zulip has a 2026 Conference channel. Drop your messages and questions there. We're also on Bluesky, Mastodon, LinkedIn, YouTube, and GitHub.
-->

---

# Thank you to our sponsors and partners!

<div class="pyr mt-3">
  <div class="pyr-row title">
    <span class="pyr-label">Title sponsor</span>
    <div class="pyr-logos"><img src="/logos/psf.svg" alt="Python Software Foundation" class="h-[4.1rem]" /></div>
  </div>
  <div class="pyr-row">
    <span class="pyr-label">Gold</span>
    <div class="pyr-logos gap-14"><img src="/logos/quansight.svg" alt="Quansight" class="h-[3.6rem]" /><img src="/logos/m37labs.svg" alt="M37Labs" class="h-[2rem]" /></div>
  </div>
  <div class="pyr-row" v-click>
    <span class="pyr-label">Silver</span>
    <div class="pyr-logos gap-10">
      <span class="flex items-center gap-2"><img src="/logos/essentia.png" alt="" class="h-[2.3rem]" /><span class="name">Essentia.dev</span></span>
      <img src="/logos/openteams.svg" alt="OpenTeams" class="h-[1.9rem]" />
      <span class="flex items-center gap-2"><img src="/logos/fossunited-dark.svg" alt="FOSS United" class="h-[1.9rem]" /><span class="tag">Event Grant</span></span>
    </div>
  </div>
  <div class="pyr-small" v-click>
    <div><span class="pyr-label">Venue host</span><div class="pyr-logos"><img src="/logos/iitm.svg" alt="IIT Madras" class="h-[2.6rem]" /></div></div>
    <div><span class="pyr-label">Community partners</span><div class="pyr-logos gap-5"><img src="/logos/fossunited-dark.svg" alt="FOSS United Foundation" class="h-[1.4rem]" /><img src="/logos/psf.svg" alt="Python Software Foundation" class="h-[2rem]" /><img src="/logos/rse-asia.png" alt="RSE Asia Association" class="h-[2.2rem]" /><img src="/logos/jetbrains.svg" alt="JetBrains" class="h-[1.8rem]" /></div></div>
    <div><span class="pyr-label">Tooling</span><div class="pyr-logos"><img src="/logos/pretalx.svg" alt="pretalx" class="h-[1.5rem]" /></div></div>
    <div><span class="pyr-label">Institutional</span><div class="pyr-logos"><img src="/logos/afrost.svg" alt="Afrost" class="h-[2.2rem]" /></div></div>
  </div>
</div>

<p class="jobs" v-after><span class="i-material-symbols-work-outline"></span>Looking for a role? Our sponsors are hiring: <a href="https://scipy.in/2026/jobs">scipy.in/2026/jobs</a></p>

<p class="absolute right-8 bottom-3 text-[0.55rem] text-[#94a3b8] !m-0">JetBrains and the JetBrains logo are trademarks of JetBrains s.r.o.</p>

<!--
Our title sponsor, the Python Software Foundation. Gold: Quansight and M37Labs.

[click] Silver: Essentia.dev and OpenTeams, and FOSS United for the event grant.

[click] IIT Madras for hosting us. Community partners: FOSS United Foundation, the PSF, RSE Asia Association, and JetBrains. pretalx for tooling, Afrost as institutional sponsor.

Job openings from our sponsors are on scipy.in/2026/jobs.

JetBrains raffle, four IDE subscriptions for attendees: add when and how it happens.
-->

---

# The people behind it

<div class="lead lead-names mt-8">
  <div><h3>Srihari Thyagarajan</h3></div>
  <div><h3>Agriya Khetarpal</h3></div>
</div>
<div class="rest rest-names">
  <div><h3>Shubham Sharma</h3></div>
  <div><h3>Sai Rahul Poruri</h3></div>
  <div><h3>Malayaja Chutani</h3></div>
</div>

<div class="text-[1.2rem] text-[#334155] mt-8" v-click>
  <p class="!m-0">A special thank you to <b>Dr. Pranay Patil</b>, who has been a huge help with everything on the IIT Madras campus!</p>
  <p class="!mt-2 !mb-0">A big thank you to Abel George Abraham, Swayam Singh, Vivek Yadav, Shalini, Snigdha, and all our volunteers, reviewers, speakers, and instructors, and to IIT Madras!</p>
</div>

<!--
Agriya and me. Shubham, who also taught the SAR workshop yesterday. Rahul and Malayaja, from the community.

Come and find us today.

[click] Dr. Pranay Patil, who has really helped us with this conference from the IIT Madras side. Thank you!

Abel, Swayam, Vivek, Shalini, and Snigdha, our volunteers, reviewers, speakers, instructors, and IIT Madras. Thank you!
-->

---
hide: true
---

# The people behind it

<div class="lead lead-photos mt-5">
  <div><img src="/team/srihari-thyagarajan.jpg" alt="Srihari Thyagarajan" /><h3>Srihari Thyagarajan</h3></div>
  <div><img src="/team/agriya-khetarpal.jpg" alt="Agriya Khetarpal" /><h3>Agriya Khetarpal</h3></div>
</div>
<div class="rest">
  <div><img src="/team/shubham-sharma.jpg" alt="Shubham Sharma" /><h3>Shubham Sharma</h3></div>
  <div><img src="/team/sai-rahul-poruri.jpg" alt="Sai Rahul Poruri" /><h3>Sai Rahul Poruri</h3></div>
  <div><img src="/team/malayaja-chutani.jpg" alt="Malayaja Chutani" /><h3>Malayaja Chutani</h3></div>
</div>

<div class="text-[1.2rem] text-[#334155] mt-4" v-click>
  <p class="!m-0">A special thank you to <b>Dr. Pranay Patil</b>, who has been a huge help with everything on the IIT Madras campus!</p>
  <p class="!mt-2 !mb-0">A big thank you to Abel George Abraham, Swayam Singh, and all our volunteers, reviewers, speakers, and instructors, and to IIT Madras!</p>
</div>

<!--
Agriya and me. Shubham, who also taught the SAR workshop yesterday. Rahul and Malayaja, from the community.

Come and find us today.

[click] Dr. Pranay Patil, who has really helped us with this conference from the IIT Madras side. Thank you!

Abel and Swayam, our volunteers, reviewers, speakers, instructors, and IIT Madras. Thank you!
-->

---
layout: brand
logo: false
transition: fade
---

<div class="flex items-center justify-between gap-10">
  <div>
    <h1 class="!text-[4rem] !leading-none">Let's get started!</h1>
    <div class="flex flex-col gap-4 mt-10 text-[1.35rem] font-bold">
      <span class="flex items-center gap-2"><span class="i-material-symbols-language"></span>scipy.in/2026</span>
      <span class="flex items-center gap-2"><span class="i-simple-icons-zulip"></span>zulip.scipy.in &gt; #2026 Conference</span>
    </div>
  </div>
  <div class="flex flex-col items-center gap-2 flex-none">
    <div class="w-[190px] h-[190px] rounded-xl bg-white p-[10px]">
      <img src="/qr/schedule.svg" alt="QR code for the schedule at scipy.in/2026/programme" class="w-full h-full" />
    </div>
    <span class="text-[1rem] font-bold">Today's schedule</span>
  </div>
</div>

<!--
Schedule QR on screen, or scipy.in/2026. The 2026 Conference channel on Zulip for everything else.

Hand over to Dharhas.
-->

---
layout: brand
logo: false
transition: fade
---

<div class="flex items-center justify-between gap-12">
  <div>
    <h1 class="!text-[4rem] !leading-[1.05]">How was it<br>for you?</h1>
    <div class="flex flex-col gap-5 mt-10 text-[1.7rem] font-bold leading-tight">
      <span class="flex items-center gap-4"><span class="i-material-symbols-favorite-outline-rounded flex-none"></span>What did you enjoy?</span>
      <span class="flex items-center gap-4"><span class="i-material-symbols-build-outline-rounded flex-none"></span>What could we do better?</span>
      <span class="flex items-center gap-4"><span class="i-material-symbols-lightbulb-outline-rounded flex-none"></span>What would you like next year?</span>
    </div>
  </div>
  <div class="flex flex-col items-center gap-3 flex-none">
    <div class="w-[290px] h-[290px] rounded-2xl bg-white p-[18px]">
      <img src="/qr/feedback.svg" alt="QR code for the feedback form" class="w-full h-full" />
    </div>
    <span class="text-[1.3rem] font-bold">Prefer to write? Scan this</span>
  </div>
</div>

<!--
Backdrop for the feedback chat in the main hall. Not part of the opening.

Check that the recording is off first, and tell the room it's off.

Ask one question at a time and pass the mic around. Anyone who'd rather write can scan the code.

Form link: form.jotform.com/263483353184057
-->
