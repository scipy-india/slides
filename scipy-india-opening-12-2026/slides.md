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

<div class="absolute inset-0 grid grid-cols-[1.15fr_1fr] items-center px-14">
  <div>
    <h1 class="!text-[3.1rem] !leading-[1.05]">Welcome to<br>SciPy India 2026</h1>
    <p class="brand text-[1.55rem] !mt-3 !mb-7">Our fourteenth edition</p>
    <p class="font-bold text-[1.1rem] !my-0 text-[#0f172a]">19 and 20 December 2026</p>
    <p class="font-bold text-[1rem] !my-1 muted">Indian Institute of Technology Madras<br>Chennai, India</p>
    <p class="text-[1.3rem] font-bold !mt-6"><a href="https://scipy.in/2026">scipy.in/2026</a></p>
  </div>
  <div class="relative w-[330px] h-[330px] justify-self-center">
    <Orbit />
    <img src="/logos/scipy-india-mark.png" alt="SciPy India logo" class="absolute inset-[42px] w-[246px] h-[246px]" />
  </div>
</div>

<div class="absolute left-14 right-14 bottom-7 flex items-center gap-3 text-[0.85rem] muted">
  <span class="pulse"></span>
  <span>We'll start in a few minutes. Find a seat, say hello to the person next to you, and join us on <a href="https://zulip.scipy.in">zulip.scipy.in</a>.</span>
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

<div class="absolute inset-0 grid grid-cols-4 gap-1 opacity-[0.16] pointer-events-none">
  <img src="/past/past-1.jpg" class="w-full h-full object-cover" alt="" />
  <img src="/past/past-2.jpg" class="w-full h-full object-cover" alt="" />
  <img src="/past/past-3.jpg" class="w-full h-full object-cover" alt="" />
  <img src="/past/past-4.jpg" class="w-full h-full object-cover" alt="" />
  <img src="/past/past-5.jpg" class="w-full h-full object-cover" alt="" />
  <img src="/past/past-6.jpg" class="w-full h-full object-cover" alt="" />
  <img src="/past/past-7.jpg" class="w-full h-full object-cover" alt="" />
  <img src="/past/past-2.jpg" class="w-full h-full object-cover" alt="" />
</div>
<div class="absolute inset-0 bg-[#005994]/60 pointer-events-none"></div>

<div class="relative">
  <p class="kicker !text-white/80 !mb-3">SciPy India, 2009 to 2026</p>
  <h1 class="!text-[4rem] !leading-none">It's been a while.</h1>
  <p class="text-[1.35rem] text-[#e6f0f8] !mt-6 max-w-[48rem] leading-snug" v-click>
    This is the first SciPy India since 2021, and our first time at IIT Madras.
  </p>
</div>

<!--
Behind us are photos from earlier SciPy India conferences, most of them from IIT Bombay.

The last edition was in 2021, so it really has been a while. Some of you might have been at those. If you were, wave. (Pause.) Nice.

[click] And this year is a bunch of firsts for us: first time back after the break, first time at IIT Madras, first time in Chennai.
-->

---

# How we got here

<div class="relative mt-14">
  <div class="absolute left-[9%] right-[9%] top-[6px] border-t-2 border-dotted border-[#cbd5e1]"></div>
  <div class="grid grid-cols-5 gap-3">
    <div class="tl">
      <span class="dot"></span>
      <div class="card h-[13.2rem]">
        <p class="year">2009</p>
        <h3>Kerala SPACE Park</h3>
        <p>Thiruvananthapuram. The very first SciPy India.</p>
      </div>
    </div>
    <div class="tl" v-click>
      <span class="dot"></span>
      <div class="card h-[13.2rem]">
        <p class="year">2010</p>
        <h3>ISB Hyderabad</h3>
        <p>Indian School of Business.</p>
      </div>
    </div>
    <div class="tl" v-click>
      <span class="dot"></span>
      <div class="card h-[13.2rem]">
        <p class="year">2011 to 2021</p>
        <h3>IIT Bombay</h3>
        <p>Home for a decade of conferences.</p>
        <p class="note">2020: online, during the pandemic</p>
      </div>
    </div>
    <div class="tl" v-click>
      <span class="dot"></span>
      <div class="card h-[13.2rem]">
        <p class="year">2025</p>
        <h3>The revival</h3>
        <p>Four community calls, and a FOSS in Science devroom at IndiaFOSS 2025.</p>
      </div>
    </div>
    <div class="tl" v-click>
      <span class="dot"></span>
      <div class="card strong h-[13.2rem]">
        <p class="year year-on-brand">2026</p>
        <h3>IIT Madras</h3>
        <p>You are here.</p>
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

<p class="lede">Scientific Python conferences run all over the world, and we're the one in India.</p>

<Stagger>
<div class="grid grid-cols-[1fr_1.05fr] gap-6 mt-7">
  <div class="card strong !p-6 flex flex-col justify-center st" style="--i:0">
    <p class="kicker">SciPy India</p>
    <h3 class="!text-[1.45rem] !mt-2">A community of practice for scientific computing in India</h3>
    <p class="!text-[0.98rem] !mt-3 !leading-relaxed">Built around free and open source software and open science, for people who write code to do research, and people who write the code that research depends on.</p>
  </div>
  <div class="flex flex-col gap-2.5">
    <div class="sib st" style="--i:1"><span class="i-material-symbols-public text-xl"></span><b>SciPy</b><span>United States</span></div>
    <div class="sib st" style="--i:2"><span class="i-material-symbols-public text-xl"></span><b>EuroSciPy</b><span>Europe</span></div>
    <div class="sib st" style="--i:3"><span class="i-material-symbols-public text-xl"></span><b>SciPy Japan</b><span>Japan</span></div>
    <div class="sib st" style="--i:4"><span class="i-material-symbols-public text-xl"></span><b>SciPy Latam</b><span>Latin America</span></div>
    <div class="sib st" style="--i:5"><span class="i-material-symbols-public text-xl"></span><b>PyData</b><span>Events in cities worldwide</span></div>
  </div>
</div>
</Stagger>


<!--
We're not doing this on our own. There's a whole family of SciPy conferences: the original SciPy in the US, EuroSciPy, SciPy Japan, SciPy Latam, and PyData events all over the place.

SciPy India is our corner of that. We think of it as a community of practice: people doing science with code, and people building the open source tools that science runs on. Free software and open science are the glue.
-->

---

# Look around: you're in good company

<Stagger>
<div class="grid grid-cols-3 gap-3.5 mt-6">
  <div class="card st" style="--i:0"><div class="icon i-material-symbols-science"></div><h3>Researchers and scientists</h3><p>From academia, industry, and government labs</p></div>
  <div class="card st" style="--i:1"><div class="icon i-material-symbols-code"></div><h3>Library builders</h3><p>The people who write and maintain the tools the rest of us import</p></div>
  <div class="card st" style="--i:2"><div class="icon i-material-symbols-co-present"></div><h3>Educators and faculty</h3><p>Teaching computational work and FOSS in science and engineering</p></div>
  <div class="card st" style="--i:3"><div class="icon i-material-symbols-dns"></div><h3>HPC specialists and sysadmins</h3><p>Keeping the clusters and computing facilities running</p></div>
  <div class="card st" style="--i:4"><div class="icon i-material-symbols-school"></div><h3>Students</h3><p>At every stage, from first course to final thesis</p></div>
  <div class="card st" style="--i:5"><div class="icon i-material-symbols-analytics"></div><h3>Data scientists and ML practitioners</h3><p>Building models and pulling insight out of messy data</p></div>
</div>
</Stagger>

<p class="text-center brand font-bold text-[1.05rem] !mt-6" v-click>Someone next to you has probably already solved the thing you're stuck on.</p>

<!--
Take a second and look around the room. (Pause.)

You've got researchers, people who build the libraries we all import, teachers, the folks who keep HPC clusters alive, a lot of students, and data and ML people.

[click] Which means someone sitting near you has probably already hit the bug you're fighting. So talk to them. Lunch and tea are good for that.
-->

---

# Two days, two buildings

<p class="lede">Both on the IIT Madras campus, about 400 metres apart.</p>

<div class="grid grid-cols-[1fr_auto_1fr] items-center gap-4 mt-6">
  <div class="card !p-0 overflow-hidden">
    <img src="/venue/physics.jpg" alt="Department of Physics, IIT Madras" class="w-full h-[11.5rem] object-cover" />
    <div class="px-4 py-3">
      <p class="kicker">Saturday 19 December</p>
      <h3 class="!mt-1">Workshops</h3>
      <p>Seminar halls, Department of Physics</p>
    </div>
  </div>
  <div class="flex flex-col items-center gap-1 brand" v-click>
    <span class="i-material-symbols-directions-walk text-3xl"></span>
    <span class="font-bold text-sm whitespace-nowrap">~400 m</span>
    <span class="i-material-symbols-arrow-right-alt text-3xl"></span>
  </div>
  <div class="card !p-0 overflow-hidden" v-after>
    <img src="/venue/icsr.jpg" alt="IC&SR Building, IIT Madras" class="w-full h-[11.5rem] object-cover" />
    <div class="px-4 py-3">
      <p class="kicker">Sunday 20 December</p>
      <h3 class="!mt-1">Conference</h3>
      <p>IC&SR Building: T.T. Jagannathan and A.M.M. Arunachalam auditoriums</p>
    </div>
  </div>
</div>

<!--
Small bit of logistics. The two days are in two different buildings.

Saturday's workshops are in the seminar halls of the Department of Physics. [click] Sunday, the conference day, is in the IC&SR Building, in the T.T. Jagannathan and A.M.M. Arunachalam auditoriums.

They're about 400 metres apart, so a five minute walk. If you're lost, ask any volunteer.
-->

---

# Saturday: five hands-on workshops

<p class="lede">Three hours each, so bring a laptop.</p>

<Stagger>
<div class="card strong mt-5 !py-3.5 st" style="--i:0">
  <p class="kicker">Invited workshop, with the Alaska Satellite Facility</p>
  <h3 class="!mt-1.5">Microwave Image Processing: Exploring realms of Earth through the lens of SAR Images, from Sentinel-1 to NISAR</h3>
  <p class="!mt-1.5">Shubham Sharma, Julia White, Alex Lewandowski</p>
</div>

<div class="grid grid-cols-2 gap-3 mt-3">
  <div class="card !py-3 st" style="--i:1"><h3>From Sliders to Custom Widgets: Interactive Science in Jupyter</h3><p>Darshan Kumar Paudyal, Anuj Kumar Singh</p></div>
  <div class="card !py-3 st" style="--i:2"><h3>Using LoRA-Tuned Teachers to Create Training Data for Edge-Ready Models</h3><p>Vivek Mittal</p></div>
  <div class="card !py-3 st" style="--i:3"><h3>Asking "What If?": Hands-on Causal Analysis with pgmpy</h3><p>Ankur Ankan</p></div>
  <div class="card !py-3 st" style="--i:4"><h3>Build, Automate & Secure: IoT with CircuitPython</h3><p>Gajendra Deshpande, Prakash Karekar</p></div>
</div>
</Stagger>

<!--
Saturday is workshop day. Five of them, three hours each, all hands-on.

The invited one is a collaboration with the Alaska Satellite Facility on SAR imagery, from Sentinel-1 all the way to NISAR, the NASA and ISRO mission. Shubham, Julia and Alex are running that.

Then four from the call for proposals: interactive widgets in Jupyter, LoRA-tuned teachers for edge models, causal analysis with pgmpy, and IoT with CircuitPython.
-->

---

# Three keynotes on Sunday

<Stagger>
<div class="grid grid-cols-3 gap-4 mt-7">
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
    <p class="talk">Towards Predictive Geoinformatics: SciPy and FOSS4G Synergies</p>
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

<div class="grid grid-cols-4 gap-5 mt-10 w-[48rem]">
  <div class="num"><CountUp :to="5" /><span>workshops</span></div>
  <div class="num"><CountUp :to="3" :delay="120" /><span>keynotes</span></div>
  <div class="num"><CountUp :to="16" :delay="240" /><span>talks</span></div>
  <div class="num"><CountUp :to="7" :delay="360" /><span>posters</span></div>
</div>


<!--
So, in numbers: five workshops, three keynotes, sixteen talks, and seven posters.

That's a lot to fit into two days, and every one of those came from someone in this community who decided to share what they're working on.
-->

---

# Sixteen talks, a lot of range

<p class="lede">From molecules to WebGPU, all on Sunday.</p>

<Stagger>
<div class="flex flex-wrap gap-2.5 mt-6">
  <span class="chip st" style="--i:0">Molecular structure search with PyAR</span>
  <span class="chip st" style="--i:1">Registries and scoped caches for feature pipelines</span>
  <span class="chip st" style="--i:2">wgblas: a BLAS library on WebGPU</span>
  <span class="chip st" style="--i:3">What neural networks learn about fluid flow</span>
  <span class="chip st" style="--i:4">Convex regularisation for image deblurring</span>
  <span class="chip st" style="--i:5">India's survey data on a laptop</span>
  <span class="chip st" style="--i:6">LLM safety checks with torch.compile</span>
  <span class="chip st" style="--i:7">eSim: open-source EDA with Python and SciPy</span>
  <span class="chip st" style="--i:8">Inside NumPy's np.bitwise_count</span>
  <span class="chip st" style="--i:9">100 million cells with CyteArc</span>
  <span class="chip st" style="--i:10">Inside LLM text watermarking</span>
  <span class="chip st" style="--i:11">PyTorch, JAX and ML compilers in the browser</span>
  <span class="chip st" style="--i:12">NumPy-QuadDType: 128-bit floats for NumPy</span>
  <span class="chip st" style="--i:13">Democratising access to Indian research</span>
  <span class="chip st" style="--i:14">cppjit: accelerating Python using C++</span>
  <span class="chip st" style="--i:15">SciPy's voyage to WebAssembly</span>
</div>
</Stagger>


<!--
Here's what the sixteen talks cover. I'm not going to read all of these out.

A few to give you the flavour: molecular structure search, a BLAS library running on WebGPU, 128-bit floats for NumPy, the story behind np.bitwise_count, watermarking LLM text, open-source chip design tools, a hundred million cells, and India's national survey data on a laptop.

Full titles and speakers are on the programme page.
-->

---

# Seven posters worth stopping for

<p class="lede">The posters are up all day on Sunday. Meet the authors at the poster session, 17:30 to 18:15.</p>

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
