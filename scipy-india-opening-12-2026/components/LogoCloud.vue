<script setup lang="ts">
import { computed } from 'vue'
import { useIsSlideActive, useNav } from '@slidev/client'

// Word cloud packed into the blue part of the SciPy India mark, with fixed positions.
// Colours match the bars beside it. Sizes are for looks.
const active = useIsSlideActive()
const { isPrintMode } = useNav()
const go = computed(() => active.value || isPrintMode.value)
</script>

<template>
  <svg class="logo-cloud" :class="{ go, print: isPrintMode }" viewBox="0 0 532 532" role="img" aria-label="Word cloud in the shape of the SciPy India logo, with the colleges, companies, open source projects and labs that attendees come from">
    <image href="/logos/scipy-india-mark.png" width="532" height="532" opacity="0.1" />
    <text style="--i:0;font-size:30.3px" fill="#005994" x="177.6" y="473.6">IIT Madras</text>
    <text style="--i:1;font-size:22.0px" fill="#2f86c6" x="350.1" y="120.6">IISc</text>
    <text style="--i:2;font-size:21.7px" fill="#2f86c6" x="246.6" y="87.6">IIT Bombay</text>
    <text style="--i:3;font-size:21.4px" fill="#b45309" x="42.1" y="231.6">Red Hat</text>
    <text style="--i:4;font-size:21.4px" fill="#0b7a6b" x="383.1" y="360.6">CERN</text>
    <text style="--i:5;font-size:20.8px" fill="#0b7a6b" x="68.6" y="289.1">OpenTeams</text>
    <text style="--i:6;font-size:20.1px" fill="#b45309" x="77.1" y="151.6">IBM</text>
    <text style="--i:7;font-size:19.1px" fill="#2f86c6" x="279.1" y="329.6">VIT</text>
    <text style="--i:8;font-size:19.1px" fill="#b45309" x="227.1" y="197.6">Adobe</text>
    <text style="--i:9;font-size:18.4px" fill="#2f86c6" x="45.6" y="267.1">IIIT Hyderabad</text>
    <text style="--i:10;font-size:18.4px" fill="#b45309" x="366.6" y="274.1">Amazon</text>
    <text style="--i:11;font-size:18.4px" fill="#0b7a6b" x="376.1" y="327.1">Quansight</text>
    <text style="--i:12;font-size:17.7px" fill="#b45309" x="121.1" y="421.6">NielsenIQ</text>
    <text style="--i:13;font-size:17.0px" fill="#2f86c6" x="181.1" y="74.1">SRM</text>
    <text style="--i:14;font-size:17.0px" fill="#b45309" x="375.6" y="307.6">Airbus</text>
    <text style="--i:15;font-size:16.3px" fill="#2f86c6" x="320.1" y="251.6">University of Madras</text>
    <text style="--i:16;font-size:15.9px" fill="#2f86c6" x="226.6" y="351.6">IIT Kharagpur</text>
    <text style="--i:17;font-size:15.9px" fill="#b45309" x="372.6" y="405.6">Ericsson</text>
    <text style="--i:18;font-size:15.9px" fill="#b45309" x="130.6" y="448.6">TCS</text>
    <text style="--i:19;font-size:15.9px" fill="#0b7a6b" x="103.6" y="170.1">napari</text>
    <text style="--i:20;font-size:15.2px" fill="#2f86c6" x="93.6" y="248.1">CUSAT</text>
    <text style="--i:21;font-size:15.2px" fill="#b45309" x="246.6" y="215.6">SAP Labs</text>
    <text style="--i:22;font-size:15.2px" fill="#b45309" x="309.6" y="61.6">HSBC</text>
    <text style="--i:23;font-size:15.2px" fill="#b45309" x="59.1" y="197.6">Sarvam AI</text>
    <text style="--i:24;font-size:15.2px" fill="#0b7a6b" x="287.6" y="232.6">JuliaHub</text>
    <text style="--i:25;font-size:14.4px" fill="#2f86c6" x="371.1" y="159.1">ISI Bangalore</text>
    <text style="--i:26;font-size:14.4px" fill="#b45309" x="107.1" y="116.1">Accenture</text>
    <text style="--i:27;font-size:14.4px" fill="#0b7a6b" x="223.6" y="54.6">QuantStack</text>
    <text style="--i:28;font-size:14.4px" fill="#0b7a6b" x="134.1" y="89.1">pgmpy</text>
    <text style="--i:29;font-size:13.7px" fill="#2f86c6" x="356.1" y="420.1">IIT Palakkad</text>
    <text style="--i:30;font-size:13.7px" fill="#2f86c6" x="406.1" y="386.6">Radboud</text>
    <text style="--i:31;font-size:13.7px" fill="#b45309" x="394.1" y="145.1">Fractal</text>
    <text style="--i:32;font-size:13.7px" fill="#0b7a6b" x="366.1" y="454.1">NIOT</text>
    <text style="--i:33;font-size:13.3px" fill="#2f86c6" x="361.6" y="289.1">Osaka Metropolitan</text>
    <text style="--i:34;font-size:13.3px" fill="#2f86c6" x="210.1" y="178.1">Galway</text>
    <text style="--i:35;font-size:13.3px" fill="#2f86c6" x="209.6" y="311.1">IISER TVM</text>
    <text style="--i:36;font-size:13.3px" fill="#b45309" x="212.6" y="489.1">Applied Materials</text>
    <text style="--i:37;font-size:13.3px" fill="#0b7a6b" x="45.6" y="319.1">ICMR</text>
    <text style="--i:38;font-size:12.9px" fill="#2f86c6" x="108.1" y="129.6">Tribhuvan</text>
    <text style="--i:39;font-size:12.9px" fill="#b45309" x="131.6" y="395.6">Pearson</text>
    <text style="--i:40;font-size:12.9px" fill="#0b7a6b" x="189.6" y="445.1">RSE Asia</text>
    <text style="--i:41;font-size:12.5px" fill="#2f86c6" x="239.6" y="370.6">Sathyabama</text>
    <text style="--i:42;font-size:12.5px" fill="#b45309" x="342.6" y="434.6">Fidelity</text>
    <text style="--i:43;font-size:11.2px" fill="#2f86c6" x="46.6" y="209.6">Andhra University</text>
  </svg>
</template>

<style>
.logo-cloud { display: block; font-family: 'Lato', sans-serif; font-weight: 900; }
.logo-cloud text { opacity: 0; }
.logo-cloud.go text { animation: logo-cloud-in 0.45s ease-out forwards; animation-delay: calc(var(--i) * 28ms + 100ms); }
.logo-cloud.print text { animation: none; opacity: 1; }
@keyframes logo-cloud-in { to { opacity: 1; } }
@media (prefers-reduced-motion: reduce) { .logo-cloud text { opacity: 1; } }
</style>
