<script setup lang="ts">
import { computed } from 'vue'
import { useIsSlideActive, useNav } from '@slidev/client'

// Word cloud with fixed positions. Colours match the bar above it; sizes are for looks.
const active = useIsSlideActive()
const { isPrintMode } = useNav()
const go = computed(() => active.value || isPrintMode.value)
</script>

<template>
  <svg class="cloud" :class="{ go, print: isPrintMode }" viewBox="0 0 912 318" role="img" aria-label="Word cloud of colleges, companies, open source projects and labs that attendees come from">
    <text style="--i:0;font-size:76px" fill="#005994" x="346" y="134">IIT Madras</text>
    <text style="--i:1;font-size:48px" fill="#2f86c6" x="123" y="261">IISc</text>
    <text style="--i:2;font-size:47px" fill="#2f86c6" x="249" y="239">IIT Bombay</text>
    <text style="--i:3;font-size:46px" fill="#b45309" x="485" y="182">Red Hat</text>
    <text style="--i:4;font-size:46px" fill="#0b7a6b" x="65" y="161">CERN</text>
    <text style="--i:5;font-size:44px" fill="#0b7a6b" x="47" y="58">OpenTeams</text>
    <text style="--i:6;font-size:42px" fill="#b45309" x="347" y="49">IBM</text>
    <text style="--i:7;font-size:39px" fill="#2f86c6" x="67" y="112">VIT</text>
    <text style="--i:8;font-size:39px" fill="#b45309" x="747" y="196">Adobe</text>
    <text style="--i:9;font-size:37px" fill="#2f86c6" x="628" y="280">IIIT Hyderabad</text>
    <text style="--i:10;font-size:37px" fill="#b45309" x="663" y="51">Amazon</text>
    <text style="--i:11;font-size:37px" fill="#0b7a6b" x="663" y="231">Quansight</text>
    <text style="--i:12;font-size:35px" fill="#b45309" x="352" y="287">NielsenIQ</text>
    <text style="--i:13;font-size:33px" fill="#2f86c6" x="100" y="216">SRM</text>
    <text style="--i:14;font-size:33px" fill="#b45309" x="554" y="215">Airbus</text>
    <text style="--i:15;font-size:31px" fill="#2f86c6" x="25" y="295">University of Madras</text>
    <text style="--i:16;font-size:30px" fill="#2f86c6" x="126" y="117">IIT Kharagpur</text>
    <text style="--i:17;font-size:30px" fill="#b45309" x="200" y="165">Ericsson</text>
    <text style="--i:18;font-size:30px" fill="#b45309" x="841" y="106">TCS</text>
    <text style="--i:19;font-size:30px" fill="#0b7a6b" x="239" y="193">napari</text>
    <text style="--i:20;font-size:28px" fill="#2f86c6" x="545" y="53">CUSAT</text>
    <text style="--i:21;font-size:28px" fill="#b45309" x="695" y="78">SAP Labs</text>
    <text style="--i:22;font-size:28px" fill="#b45309" x="729" y="156">HSBC</text>
    <text style="--i:23;font-size:28px" fill="#b45309" x="587" y="310">Sarvam AI</text>
    <text style="--i:24;font-size:28px" fill="#0b7a6b" x="322" y="73">JuliaHub</text>
    <text style="--i:25;font-size:26px" fill="#2f86c6" x="158" y="82">ISI Bangalore</text>
    <text style="--i:26;font-size:26px" fill="#b45309" x="489" y="250">Accenture</text>
    <text style="--i:27;font-size:26px" fill="#0b7a6b" x="328" y="188">QuantStack</text>
    <text style="--i:28;font-size:26px" fill="#0b7a6b" x="436" y="35">pgmpy</text>
    <text style="--i:29;font-size:24px" fill="#2f86c6" x="197" y="27">IIT Palakkad</text>
    <text style="--i:30;font-size:24px" fill="#2f86c6" x="323" y="156">Radboud</text>
    <text style="--i:31;font-size:24px" fill="#b45309" x="207" y="263">Fractal</text>
    <text style="--i:32;font-size:24px" fill="#0b7a6b" x="16" y="186">NIOT</text>
    <text style="--i:33;font-size:23px" fill="#2f86c6" x="698" y="21">Osaka Metropolitan</text>
    <text style="--i:34;font-size:23px" fill="#2f86c6" x="811" y="155">Galway</text>
    <text style="--i:35;font-size:23px" fill="#2f86c6" x="735" y="129">IISER TVM</text>
    <text style="--i:36;font-size:23px" fill="#b45309" x="723" y="306">Applied Materials</text>
    <text style="--i:37;font-size:23px" fill="#0b7a6b" x="407" y="308">ICMR</text>
    <text style="--i:38;font-size:22px" fill="#2f86c6" x="802" y="46">Tribhuvan</text>
    <text style="--i:39;font-size:22px" fill="#b45309" x="32" y="238">Pearson</text>
    <text style="--i:40;font-size:22px" fill="#0b7a6b" x="537" y="281">RSE Asia</text>
    <text style="--i:41;font-size:21px" fill="#2f86c6" x="531" y="20">Sathyabama</text>
    <text style="--i:42;font-size:21px" fill="#b45309" x="16" y="263">Fidelity</text>
    <text style="--i:43;font-size:18px" fill="#2f86c6" x="437" y="70">Andhra University</text>
  </svg>
</template>

<style>
.cloud { display: block; width: 100%; font-family: 'Lato', sans-serif; font-weight: 900; }
.cloud text { opacity: 0; }
.cloud.go text { animation: cloud-in 0.45s ease-out forwards; animation-delay: calc(var(--i) * 28ms + 100ms); }
.cloud.print text { animation: none; opacity: 1; }
@keyframes cloud-in { to { opacity: 1; } }
@media (prefers-reduced-motion: reduce) { .cloud text { opacity: 1; } }
</style>
