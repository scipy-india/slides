---
theme: seriph
title: Welcome to SciPy India 2026
info: Opening slides for SciPy India 2026, IIT Madras, Chennai.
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
    <p class="font-bold text-[1.2rem] !mt-1 !mb-0 muted">IIT Madras, Chennai</p>
    <p class="text-[1.4rem] font-bold !mt-4 !mb-0"><a href="https://scipy.in/2026">scipy.in/2026</a></p>
    <div class="waiting">
      <span class="pulse"></span>
      <p>We'll start in a few minutes. Grab a seat (the front rows are friendlier than they look) and say hi on <b>zulip.scipy.in</b> while you wait.</p>
    </div>
  </div>
  <div class="relative w-[330px] h-[330px] justify-self-center">
    <Orbit />
    <img src="/logos/scipy-india-mark.png" alt="SciPy India logo" class="absolute inset-[42px] w-[246px] h-[246px]" />
    <div class="edition"><div><b>14th</b><span>edition</span></div></div>
  </div>
</div>


<!--
This one loops while people walk in, so nothing to say until we start.

When the room has filled up: "Good morning, everyone! Welcome to SciPy India 2026. I'm Srihari, this is Agriya, and we're two of the people who put this together. Thanks for being here so early on a Sunday." (Adjust for Saturday if we open on workshop day.)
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
  <p class="text-[1.45rem] text-white !mt-5 !mb-0 leading-snug">This is our first SciPy India since 2021,<br>and we're starting it back up here at IIT Madras.</p>
  <p class="text-[1.1rem] text-[#e6f0f8] !mt-3 !mb-0">Earlier editions ran at IIT Bombay and a few other places. The archive is at <b class="text-white">scipy.in/past-editions</b>.</p>
</div>

<!--
Behind us are photos from earlier SciPy India conferences, most of them from IIT Bombay.

The last edition was in 2021, so it really has been a while. Some of you might have been at those. If you were, wave. (Pause.) Nice.

[click] And this year is a bunch of firsts for us: first time back after the break, first time at IIT Madras, first time in Chennai.
-->

---

# How we got here

<div class="relative mt-16">
  <div class="absolute left-[9%] right-[9%] top-[6px] border-t-2 border-dotted border-[#cbd5e1]"></div>
  <div class="grid grid-cols-[1.3fr_0.9fr_1.25fr_1.15fr_1fr] gap-3">
    <div class="tl">
      <span class="dot"></span>
      <div class="card">
        <p class="year">2009</p>
        <h3>Thiruvananthapuram</h3>
        <p>The first SciPy India</p>
      </div>
    </div>
    <div class="tl" v-click>
      <span class="dot"></span>
      <div class="card">
        <p class="year">2010</p>
        <h3>Hyderabad</h3>
        <p>At ISB</p>
      </div>
    </div>
    <div class="tl" v-click>
      <span class="dot"></span>
      <div class="card">
        <p class="year">2011 to 2021</p>
        <h3>IIT Bombay</h3>
        <p>Online in 2020</p>
      </div>
    </div>
    <div class="tl" v-click>
      <span class="dot"></span>
      <div class="card">
        <p class="year">2025</p>
        <h3>Starting again</h3>
        <p>Community calls and an IndiaFOSS devroom</p>
      </div>
    </div>
    <div class="tl" v-click>
      <span class="dot"></span>
      <div class="card strong">
        <p class="year year-on-brand">2026</p>
        <h3>IIT Madras, Chennai</h3>
      </div>
    </div>
  </div>
</div>


<!--
Quick history, so you know what you've walked into.

SciPy India started in 2009 at the Kerala SPACE Park in Thiruvananthapuram. [click] In 2010 it moved to ISB in Hyderabad. [click] Then IIT Bombay hosted it for about a decade, with 2020 going online like everything else that year.

[click] Last year a few of us started it back up: four community calls, and a FOSS in Science devroom at IndiaFOSS 2025. [click] And that brings us here, to IIT Madras.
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
We're not doing this on our own. There's a whole family of SciPy conferences: the original SciPy in the US, EuroSciPy, SciPy Japan, SciPy Latam, and PyData events all over the place.

SciPy India is our corner of that. We think of it as a community of practice: people doing science with code, and people building the open source tools that science runs on. Free software and open science are the glue.
-->

---

# Who's in the room

<div class="chart-slot mt-7">
  <span class="i-material-symbols-bar-chart-rounded"></span>
  <p class="todo">Attendee chart: roles and affiliations, from the registration data</p>
</div>

<!--
TODO(audience chart): replace .chart-slot with two horizontal bar charts side by side,
sorted by count, one hue (#005994), count at the end of each bar.
Expected data, from the registration export:
  roles:        [{ label: 'Student', count: 0 }, { label: 'Researcher', count: 0 }, ...]
  affiliations: [{ label: 'Academia', count: 0 }, { label: 'Industry', count: 0 }, ...]
-->

<!--
Take a second and look around the room. (Pause.)

You've got researchers, people who build the libraries we all import, teachers, the folks who keep HPC clusters alive, a lot of students, and data and ML people.

[click] Which means someone sitting near you has probably already hit the bug you're fighting. So talk to them. Lunch and tea are good for that.
-->

---

# Around campus

<div class="grid grid-cols-2 gap-5 mt-6">
  <div class="card !p-0 overflow-hidden">
    <img src="/venue/physics.jpg" alt="Department of Physics, IIT Madras" class="w-full h-[9.6rem] object-cover" />
    <div class="px-5 py-3.5">
      <p class="kicker">Saturday 19 December</p>
      <h3 class="!mt-1">Department of Physics</h3>
      <p>Workshops in classrooms HSB 210, 226 and 310</p>
    </div>
  </div>
  <div class="card !p-0 overflow-hidden">
    <img src="/venue/icsr.jpg" alt="IC&SR Building, IIT Madras" class="w-full h-[9.6rem] object-cover" />
    <div class="px-5 py-3.5">
      <p class="kicker">Today, Sunday 20 December</p>
      <h3 class="!mt-1">IC&SR Building</h3>
      <p>T.T. Jagannathan and A.M.M. Arunachalam auditoriums</p>
    </div>
  </div>
</div>

<div class="bus mt-5">
  <span class="i-material-symbols-directions-bus"></span>
  <p>Campus buses run from the main gate every 15 to 20 minutes. It's a long walk, so take the bus.</p>
</div>

<!--
Small bit of logistics. The two days are in two different buildings.

Saturday's workshops are in the seminar halls of the Department of Physics. [click] Sunday, the conference day, is in the IC&SR Building, in the T.T. Jagannathan and A.M.M. Arunachalam auditoriums.

They're about 400 metres apart, so a five minute walk. If you're lost, ask any volunteer.
-->

---

# Saturday's workshops

<div class="card strong mt-4 !py-3 !px-5 grid grid-cols-[1fr_auto] gap-6 items-center">
  <div>
    <p class="kicker">Invited workshop, with the Alaska Satellite Facility</p>
    <h3 class="!mt-1 !text-[1.12rem] !leading-snug">Microwave Image Processing: Exploring realms of Earth through the lens of SAR Images, from Sentinel-1 to NISAR</h3>
    <p class="!mt-1.5">Shubham Sharma, Julia White, Alex Lewandowski</p>
  </div>
  <div class="ws-room-strong">Room 210<span>09:00 and 13:00, in two parts</span></div>
</div>

<div class="ws-grid mt-3">
  <span class="ws-room">Room 310</span>
  <div class="ws"><h3><span class="time">09:00</span>Asking "What If?": Hands-on Causal Analysis with pgmpy</h3><p>Ankur Ankan</p></div>
  <div class="ws"><h3><span class="time">13:00</span>From Sliders to Custom Widgets: Interactive Science in Jupyter</h3><p>Darshan Kumar Paudyal, Anuj Kumar Singh</p></div>
  <span class="ws-room">Room 226</span>
  <div class="ws"><h3><span class="time">09:30</span>Using LoRA-Tuned Teachers to Create Training Data for Edge-Ready Models</h3><p>Vivek Mittal, Karan Singh</p></div>
  <div class="ws"><h3><span class="time">13:30</span>Build, Automate & Secure: IoT with CircuitPython</h3><p>Gajendra Deshpande, Prakash Karekar</p></div>
</div>

<!--
Saturday is workshop day. Five of them, three hours each, all hands-on.

The invited one is a collaboration with the Alaska Satellite Facility on SAR imagery, from Sentinel-1 all the way to NISAR, the NASA and ISRO mission. Shubham, Julia and Alex are running that.

Then four from the call for proposals: interactive widgets in Jupyter, LoRA-tuned teachers for edge models, causal analysis with pgmpy, and IoT with CircuitPython.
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
Sunday has three keynotes.

We open at 09:15 with Dharhas Pothina, CTO at OpenTeams, on eighteen years of SciPy and what trust and community mean now that AI is everywhere.

At 11:55 it's Usha Rengaraju, Kaggle Grandmaster and JAX GDE, on using JAX for scientific computing, well beyond deep learning.

And at 13:30, Venkatesh Raghavan, Professor Emeritus at Osaka Metropolitan University, on where SciPy and the FOSS4G geospatial world meet.
-->

---
layout: center
---

<h1 class="text-center">The weekend in numbers</h1>

<div class="grid grid-cols-3 gap-4 mt-8 w-[52rem]">
  <div class="num strong"><CountUp :to="34" /><span>speakers and instructors</span></div>
  <div class="num"><CountUp :to="16" :delay="100" /><span>talks, in two tracks</span></div>
  <div class="num"><CountUp :to="5" :delay="200" /><span>workshops, in three rooms</span></div>
  <div class="num"><CountUp :to="3" :delay="300" /><span>keynotes</span></div>
  <div class="num"><CountUp :to="7" :delay="400" /><span>posters</span></div>
  <div class="num"><span class="todo !text-[1.1rem]">add count</span><span>registrations</span></div>
</div>


<!--
So, in numbers: five workshops, three keynotes, sixteen talks, and seven posters.

That's a lot to fit into two days, and every one of those came from someone in this community who decided to share what they're working on.
-->

---
class: talks-slide
---

# Talks this morning

<div class="talks mt-6">
  <span></span><span class="talks-head">T.T. Jagannathan Auditorium</span><span class="talks-head">A.M.M. Arunachalam Auditorium</span>
  <span class="talks-time">10:10</span>
  <div class="tk"><b>Bridging Variational Priors and Deep Networks</b><span>G Pavithra</span></div>
  <div class="tk"><b>cppjit: Accelerating Python using C++</b><span>Vipul Cariappa, Aaron Jomy</span></div>
  <span class="talks-time">10:45</span>
  <div class="tk"><b>Inside NumPy's np.bitwise_count</b><span>Ganesh Kathiresan</span></div>
  <div class="tk"><b>Train in Your Tab</b><span>Anutosh Bhat</span></div>
  <span class="talks-time">11:20</span>
  <div class="tk"><b>Research behind the walls</b><span>Dr. Lakshmanan Nataraj, Sahas Vivek</span></div>
  <div class="tk"><b>What Do Neural Networks Learn About Fluid Flow?</b><span>Abel George Abraham</span></div>
</div>

<!--
Three talks in each hall before Usha's keynote. This hall is TTJ, the other one is AMM, next door.
-->

---
class: talks-slide
---

# Talks this afternoon

<div class="talks mt-2">
  <span></span><span class="talks-head">T.T. Jagannathan Auditorium</span><span class="talks-head">A.M.M. Arunachalam Auditorium</span>
  <span class="talks-time">14:20</span>
  <div class="tk"><b>National surveys of India for one and all</b><span>Saket Choudhary</span></div>
  <div class="tk"><b>wgblas: A BLAS library on WebGPU</b><span>Manit Roy</span></div>
  <span class="talks-time">14:55</span>
  <div class="tk"><b>Mirror, Mirror on the Wall, Who Wrote This Text After All</b><span>Stuti Jain, Palak Jain</span></div>
  <div class="tk"><b>Lazy Is Fast</b><span>Sharat Gujamagadi</span></div>
  <span class="talks-time">15:30</span>
  <div class="tk"><b>Beyond the First Minimum</b><span>Anoop Ayyappan</span></div>
  <div class="tk"><b>eSim: Open-Source Electronic Design Automation with Python and SciPy</b><span>Sumanto Kar, Varadharam R S</span></div>
  <span class="talks-time">16:10</span>
  <div class="tk"><b>Compiling Guardrails</b><span>Aheli Poddar, Arkadip Maitra</span></div>
  <div class="tk"><b>Aboard the Ship of Theseus</b><span>Agriya Khetarpal</span></div>
  <span class="talks-time">16:45</span>
  <div class="tk"><b>NumPy-QuadDType: A cross-platform 128-bit floating point data-type for NumPy</b><span>Swayam Singh</span></div>
  <div class="tk"><b>Rethinking Scientific Computing with Python at Scale</b><span>Gautam Ahuja</span></div>
</div>

<!--
Here's what the sixteen talks cover. I'm not going to read all of these out.

A few to give you the flavour: molecular structure search, a BLAS library running on WebGPU, 128-bit floats for NumPy, the story behind np.bitwise_count, watermarking LLM text, open-source chip design tools, a hundred million cells, and India's national survey data on a laptop.

Full titles and speakers are on the programme page.
-->

---

# Posters

<p class="lede">Up all day in the poster area. The authors are at their posters from 17:30 to 18:15.</p>

<Stagger>
<div class="grid grid-cols-2 gap-x-4 gap-y-2.5 mt-5">
  <div class="poster st" style="--i:0"><span>01</span>Train the readout: reservoir computing for scientific time series</div>
  <div class="poster st" style="--i:1"><span>02</span>Graph Neural Networks for High-Resolution Weather Prediction: Inside Neural-LAM</div>
  <div class="poster st" style="--i:2"><span>03</span>Exploring Inference-Time Techniques for Child Speech Recognition</div>
  <div class="poster st" style="--i:3"><span>04</span>Rutuja: an R package for climate and health modelling</div>
  <div class="poster st" style="--i:4"><span>05</span>Typing napari: from Any to certainty</div>
  <div class="poster st" style="--i:5"><span>06</span>Megawatts and Magnitudes: what orbital AI data centres cost</div>
  <div class="poster st" style="--i:6"><span>07</span>Testing Topological Claims in Single-Cell Perturbation Data</div>
</div>
</Stagger>


<!--
And seven posters. Please actually go and talk to the poster authors, it's the best way to get a proper conversation going.

Reservoir computing, weather prediction with graph neural networks, child speech recognition, climate and health modelling in R, typing napari, what it would cost to put AI data centres in orbit, and single-cell perturbation data.
-->

---

# The practical bits

<p class="lede">Anything else, find someone with a volunteer badge.</p>

<div class="grid grid-cols-2 gap-4 mt-6">
  <div class="card flex gap-4 !p-5">
    <div class="icon i-material-symbols-wifi !text-[2rem] !mb-0"></div>
    <div><h3>Wi-Fi</h3><p>Network: <span class="todo">add network name</span></p><p>Password: <span class="todo">add password</span></p></div>
  </div>
  <div class="card flex gap-4 !p-5">
    <div class="icon i-material-symbols-local-cafe !text-[2rem] !mb-0"></div>
    <div><h3>Food and tea</h3><p>Where: <span class="todo">add location</span></p><p>When: <span class="todo">add break times</span></p></div>
  </div>
  <div class="card flex gap-4 !p-5">
    <div class="icon i-material-symbols-support-agent !text-[2rem] !mb-0"></div>
    <div><h3>Help desk</h3><p>Where: <span class="todo">add help desk location</span></p></div>
  </div>
  <div class="card flex gap-4 !p-5">
    <div class="icon i-material-symbols-wc !text-[2rem] !mb-0"></div>
    <div><h3>Washrooms</h3><p>Where: <span class="todo">add directions</span></p></div>
  </div>
</div>

<!--
Practical bits before we get going.

Wi-Fi: (read out network and password). Food and tea: (where and when). The help desk is (location), and the washrooms are (directions).

If you need anything at all, look for a volunteer badge.
-->

---
layout: brand
logo: false
transition: fade
---

<p class="kicker !text-white/80 !mb-3">Code of conduct</p>
<h1 class="!text-[4rem] !leading-none">Be kind.</h1>

<div class="mt-8 max-w-[44rem] text-[1.25rem] leading-relaxed text-[#e6f0f8]">
  <p class="!my-0">Our code of conduct covers everyone here this weekend, including us.</p>
  <p class="!mt-2 font-bold text-white">scipy.in/2026/coc.html</p>
  <p class="!mt-6" v-click>If something isn't right, find any organiser or volunteer, or write to <b class="text-white">info@scipy.in</b>. We'll listen, and we'll act on it.</p>
</div>

<!--
This one's short, and it matters.

We have a code of conduct, and it applies to everyone here: attendees, speakers, sponsors, volunteers, and us organisers too. It's at scipy.in/2026/coc.html.

[click] If anything makes you uncomfortable, come find any of us or any volunteer, or email info@scipy.in. We'll take it seriously.
-->

---

# Keep the conversation going

<div class="grid grid-cols-[1fr_1.35fr] gap-5 mt-7">
  <div class="card strong !p-6 flex flex-col justify-center">
    <div class="i-simple-icons-zulip text-[2.4rem] mb-3"></div>
    <p class="kicker">Our chat</p>
    <h3 class="!text-[1.7rem] !mt-1">zulip.scipy.in</h3>
    <p class="!text-[0.98rem] !mt-2 !leading-relaxed">Ask questions during the talks, and keep chatting with speakers and each other after the weekend.</p>
  </div>
  <Stagger>
  <div class="grid grid-cols-1 gap-2">
    <div class="soc st" style="--i:0"><span class="i-simple-icons-bluesky"></span><b>Bluesky</b><span>bsky.app/profile/scipy.in</span></div>
    <div class="soc st" style="--i:1"><span class="i-simple-icons-mastodon"></span><b>Mastodon</b><span>@scipyindia@fosstodon.org</span></div>
    <div class="soc st" style="--i:2"><span class="i-simple-icons-linkedin"></span><b>LinkedIn</b><span>linkedin.com/company/scipyindia</span></div>
    <div class="soc st" style="--i:3"><span class="i-simple-icons-youtube"></span><b>YouTube</b><span>youtube.com/@scipy-india</span></div>
    <div class="soc st" style="--i:4"><span class="i-simple-icons-github"></span><b>GitHub</b><span>github.com/scipy-india</span></div>
  </div>
  </Stagger>
</div>

<p class="text-sm muted !mt-3 text-right">Talk recordings go up on YouTube after the event.</p>


<!--
The best place to talk to us, and to each other, is Zulip at zulip.scipy.in. If you have a question during a talk, drop it in there and we'll pass it on to the speaker.

We're also on Bluesky, Mastodon and LinkedIn. Recordings of the talks will go up on our YouTube channel after the event, and our code lives on GitHub.
-->

---

# Thank you to our sponsors

<div class="flex flex-col gap-3 mt-6">
  <div class="tier">
    <span class="label">Venue host</span>
    <div class="logos"><img src="/logos/iitm.svg" alt="IIT Madras" class="h-[3.4rem]" /><span class="name">Indian Institute of Technology Madras</span></div>
  </div>
  <div class="tier" v-click>
    <span class="label">Gold</span>
    <div class="logos"><img src="/logos/quansight.svg" alt="Quansight" class="h-[4rem]" /><img src="/logos/m37labs.svg" alt="M37Labs" class="h-[1.6rem]" /></div>
  </div>
  <div class="tier" v-click>
    <span class="label">Silver</span>
    <div class="logos">
      <span class="flex items-center gap-2"><img src="/logos/essentia.png" alt="" class="h-[2.2rem]" /><span class="name">Essentia.dev</span></span>
      <img src="/logos/openteams.svg" alt="OpenTeams" class="h-[1.9rem]" />
      <span class="flex items-center gap-2"><img src="/logos/fossunited-dark.svg" alt="FOSS United" class="h-[1.9rem]" /><span class="tag">Event Grant</span></span>
    </div>
  </div>
  <div class="grid grid-cols-2 gap-3" v-click>
    <div class="tier"><span class="label">Tooling</span><div class="logos"><img src="/logos/pretalx.svg" alt="pretalx" class="h-[2rem]" /></div></div>
    <div class="tier"><span class="label">Institutional</span><div class="logos"><img src="/logos/afrost.svg" alt="Afrost" class="h-[2.8rem]" /></div></div>
  </div>
</div>


<!--
None of this happens without our sponsors, so a proper thank you.

IIT Madras, for hosting us on this campus. [click] Our Gold sponsors, Quansight and M37Labs. [click] Our Silver sponsors, Essentia.dev and OpenTeams, and FOSS United for the event grant. [click] pretalx, whose open source software runs our call for proposals and schedule, and Afrost, our institutional sponsor.

If you see anyone from these folks around, say thanks.
-->

---

# Community partners

<Stagger>
<div class="grid grid-cols-2 gap-4 mt-7">
  <div class="card partner st" style="--i:0"><img src="/logos/fossunited-dark.svg" alt="FOSS United Foundation" class="h-[3.4rem]" /><p>Incubates and supports SciPy India</p></div>
  <div class="card partner st" style="--i:1"><img src="/logos/psf.svg" alt="Python Software Foundation" class="h-[3.8rem]" /><p>SciPy India is an official PSF community partner</p></div>
  <div class="card partner st" style="--i:2"><span class="flex items-center gap-3"><img src="/logos/rse-asia.png" alt="" class="h-[3.8rem]" /><span class="font-bold text-[1.05rem] text-[#0f172a]">RSE Asia Association</span></span><p>Supporting research software engineers across Asia</p></div>
  <div class="card partner st" style="--i:3"><img src="/logos/jetbrains.svg" alt="JetBrains" class="h-[3rem]" /><p>Four annual IDE subscriptions, raffled among attendees</p></div>
</div>
</Stagger>


<!--
And our community partners.

The FOSS United Foundation, which incubates SciPy India. The Python Software Foundation, we're an official community partner. The RSE Asia Association, who support research software engineers across the region.

And JetBrains, who've given us four annual IDE subscriptions to raffle among you. (Add how and when the raffle happens.)
-->

---

# The people behind it

<p class="lede">The organising team for SciPy India 2026.</p>

<Stagger>
<div class="grid grid-cols-5 gap-3 mt-10">
  <div class="person st" style="--i:0">Srihari Thyagarajan</div>
  <div class="person st" style="--i:1">Agriya Khetarpal</div>
  <div class="person st" style="--i:2">Sai Rahul Poruri</div>
  <div class="person st" style="--i:3">Malayaja Chutani</div>
  <div class="person st" style="--i:4">Shubham Sharma</div>
</div>
</Stagger>

<div class="card strong mt-8 !p-6" v-click>
  <p class="kicker">And a big thank you to</p>
  <p class="!text-[1.12rem] !text-white !mt-2 font-bold">our volunteers, proposal reviewers, speakers, workshop instructors, and IIT Madras.</p>
</div>


<!--
Quick word on who's behind this. The organising team is Agriya and me, Rahul, Malayaja, and Shubham.

[click] But the list of people who made this happen is much longer: the volunteers you'll see all weekend, everyone who reviewed proposals, our speakers and workshop instructors, and IIT Madras. Thank you, all of you.
-->

---
layout: brand
logo: false
transition: fade
---

<div class="flex items-center justify-between gap-10">
  <div>
    <h1 class="!text-[4.2rem] !leading-none">Let's get started!</h1>
    <p class="text-[1.5rem] text-[#e6f0f8] !mt-5">Enjoy SciPy India 2026.</p>
    <div class="flex gap-8 mt-10 text-[1.15rem] font-bold">
      <span class="flex items-center gap-2"><span class="i-material-symbols-language"></span>scipy.in/2026</span>
      <span class="flex items-center gap-2"><span class="i-simple-icons-zulip"></span>zulip.scipy.in</span>
    </div>
  </div>
  <div class="w-[200px] h-[200px] rounded-full bg-white p-[14px] flex-none">
    <img src="/logos/scipy-india-mark.png" alt="SciPy India logo" class="w-full h-full" />
  </div>
</div>

<!--
That's it from us. The full schedule is on scipy.in/2026, and Zulip is where the conversation happens.

Enjoy the weekend, and let's get started! (Hand over to the first session.)
-->
