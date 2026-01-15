<html>
<body>
<!--StartFragment--><h1 data-start="94" data-end="151">Day 8 — Audio Filtering + M5Core2 (AHT20) MQTT Pipeline</h1>
<h2 data-start="153" data-end="164">Overview</h2>
<p data-start="165" data-end="194">Today I worked on two tracks:</p>
<ol data-start="195" data-end="339">
<li data-start="195" data-end="261">
<p data-start="198" data-end="261">Audio signal processing in Python (filtering + visualization)</p>
</li>
<li data-start="262" data-end="339">
<p data-start="265" data-end="339">IoT sensing pipeline using M5Core2 + AHT20, sending data to an MQTT broker</p>
</li>
</ol>
<p data-start="341" data-end="365">&lt;표 1&gt; Day 8 Task Summary</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Track | What I built | Output
-- | -- | --
Audio | Low-pass / High-pass filtering + frequency visualization | Spectrogram & FFT plots
IoT | Temperature/Humidity sensing + MQTT publish | JSON payload to MQTT topic + device display

</div></div>
<hr data-start="611" data-end="614">
<h2 data-start="616" data-end="654">1) Audio Signal Processing (Python)</h2>
<h3 data-start="656" data-end="664">Goal</h3>
<ul data-start="665" data-end="770">
<li data-start="665" data-end="770">
<p data-start="667" data-end="770">Apply frequency filters to an audio recording and visualize changes in both time and frequency domains.</p>
</li>
</ul>
<h3 data-start="772" data-end="786">What I did</h3>
<ul data-start="787" data-end="1021">
<li data-start="787" data-end="826">
<p data-start="789" data-end="826">Loaded a <code data-start="798" data-end="804">.wav</code> file using librosa.</p>
</li>
<li data-start="827" data-end="912">
<p data-start="829" data-end="912">Implemented Butterworth filtering (low-pass / high-pass, and optional band-pass).</p>
</li>
<li data-start="913" data-end="1021">
<p data-start="915" data-end="939">Visualized results with:</p>
<ul data-start="942" data-end="1021">
<li data-start="942" data-end="981">
<p data-start="944" data-end="981">FFT magnitude plot (frequency domain)</p>
</li>
<li data-start="984" data-end="1021">
<p data-start="986" data-end="1021">Spectrogram (time–frequency domain)</p>
</li>
</ul>
</li>
</ul>
<p data-start="1023" data-end="1047">&lt;데이터 1&gt; Inputs/Outputs</p>
<ul data-start="1048" data-end="1145">
<li data-start="1048" data-end="1087">
<p data-start="1050" data-end="1087">Input: recorded audio file (<code data-start="1078" data-end="1084">.wav</code>)</p>
</li>
<li data-start="1088" data-end="1145">
<p data-start="1090" data-end="1145">Output: filtered waveform + FFT plot + spectrogram plot</p>
</li>
</ul>
<p data-start="1147" data-end="1191">&lt;코드 1&gt; Main Pipeline Components (conceptual)</p>
<ul data-start="1192" data-end="1385">
<li data-start="1192" data-end="1217">
<p data-start="1194" data-end="1217"><code data-start="1194" data-end="1217">load_audio(file_path)</code></p>
</li>
<li data-start="1218" data-end="1271">
<p data-start="1220" data-end="1271"><code data-start="1220" data-end="1271">apply_filter(audio, sr, filter_type, cutoff_freq)</code></p>
</li>
<li data-start="1272" data-end="1329">
<p data-start="1274" data-end="1329"><code data-start="1274" data-end="1329">apply_bandpass_filter(audio, sr, low_freq, high_freq)</code></p>
</li>
<li data-start="1330" data-end="1353">
<p data-start="1332" data-end="1353"><code data-start="1332" data-end="1353">plot_fft(audio, sr)</code></p>
</li>
<li data-start="1354" data-end="1385">
<p data-start="1356" data-end="1385"><code data-start="1356" data-end="1385">plot_spectrogram(audio, sr)</code></p>
</li>
</ul>
<p data-start="1387" data-end="1432">&lt;그림 1&gt; Visualization produced (description)</p>
<ul data-start="1433" data-end="1529">
<li data-start="1433" data-end="1529">
<p data-start="1435" data-end="1529">Spectrogram showing energy distribution over time across frequency bands (log-frequency scale)</p>
</li>
</ul>
<hr data-start="1531" data-end="1534">
<h2 data-start="1536" data-end="1584">2) M5Core2 + AHT20 + MQTT (IoT Data Pipeline)</h2>
<h3 data-start="1586" data-end="1594">Goal</h3>
<ul data-start="1595" data-end="1688">
<li data-start="1595" data-end="1688">
<p data-start="1597" data-end="1688">Read temperature &amp; humidity from AHT20 and publish the values to an MQTT broker over Wi-Fi.</p>
</li>
</ul>
<h3 data-start="1690" data-end="1704">What I did</h3>
<ul data-start="1705" data-end="2231">
<li data-start="1705" data-end="1938">
<p data-start="1707" data-end="1737">Built an Arduino sketch using:</p>
<ul data-start="1740" data-end="1938">
<li data-start="1740" data-end="1800">
<p data-start="1742" data-end="1800"><code data-start="1742" data-end="1753">M5Unified</code> for device initialization and display output</p>
</li>
<li data-start="1803" data-end="1849">
<p data-start="1805" data-end="1849"><code data-start="1805" data-end="1821">Adafruit_AHTX0</code> for AHT20 sensor readings</p>
</li>
<li data-start="1852" data-end="1890">
<p data-start="1854" data-end="1890"><code data-start="1854" data-end="1868">PubSubClient</code> for MQTT publishing</p>
</li>
<li data-start="1893" data-end="1938">
<p data-start="1895" data-end="1938"><code data-start="1895" data-end="1908">ArduinoJson</code> for JSON payload formatting</p>
</li>
</ul>
</li>
<li data-start="1939" data-end="2231">
<p data-start="1941" data-end="1970">Implemented the runtime flow:</p>
<ol data-start="1973" data-end="2231">
<li data-start="1973" data-end="2004">
<p data-start="1976" data-end="2004">Initialize M5Core2 + display</p>
</li>
<li data-start="2007" data-end="2041">
<p data-start="2010" data-end="2041">Initialize I2C and detect AHT20</p>
</li>
<li data-start="2044" data-end="2063">
<p data-start="2047" data-end="2063">Connect to Wi-Fi</p>
</li>
<li data-start="2066" data-end="2101">
<p data-start="2069" data-end="2101">Connect/reconnect to MQTT broker</p>
</li>
<li data-start="2104" data-end="2123">
<p data-start="2107" data-end="2123">Read sensor data</p>
</li>
<li data-start="2126" data-end="2158">
<p data-start="2129" data-end="2158">Publish JSON to an MQTT topic</p>
</li>
<li data-start="2161" data-end="2231">
<p data-start="2164" data-end="2231">Show live readings on the device screen (refresh every few seconds)</p>
</li>
</ol>
</li>
</ul>
<p data-start="2233" data-end="2260">&lt;데이터 1&gt; JSON Payload Format</p>
<ul data-start="2261" data-end="2332">
<li data-start="2261" data-end="2289">
<p data-start="2263" data-end="2289">Keys: <code data-start="2269" data-end="2274">loc</code>, <code data-start="2276" data-end="2282">temp</code>, <code data-start="2284" data-end="2289">hum</code></p>
</li>
<li data-start="2290" data-end="2332">
<p data-start="2292" data-end="2332">Published to a topic like: <code data-start="2319" data-end="2332">lab/temphum</code></p>
</li>
</ul>
<p data-start="2334" data-end="2371">&lt;그림 1&gt; Runtime behavior (description)</p>
<ul data-start="2372" data-end="2469">
<li data-start="2372" data-end="2469">
<p data-start="2374" data-end="2412">The M5Core2 screen continuously shows:</p>
<ul data-start="2415" data-end="2469">
<li data-start="2415" data-end="2431">
<p data-start="2417" data-end="2431">Location label</p>
</li>
<li data-start="2434" data-end="2452">
<p data-start="2436" data-end="2452">Temperature (°C)</p>
</li>
<li data-start="2455" data-end="2469">
<p data-start="2457" data-end="2469">Humidity (%)</p>
</li>
</ul>
</li>
</ul>
<p data-start="2471" data-end="2494">&lt;코드 1&gt; Key Modules Used</p>
<ul data-start="2495" data-end="2639">
<li data-start="2495" data-end="2538">
<p data-start="2497" data-end="2538">Wi-Fi connection + MQTT reconnect logic</p>
</li>
<li data-start="2539" data-end="2596">
<p data-start="2541" data-end="2596">AHT20 sensor read + JSON serialization + MQTT publish</p>
</li>
<li data-start="2597" data-end="2639">
<p data-start="2599" data-end="2639">Display refresh for real-time feedback</p></li></ul><!--EndFragment-->
</body>
</html>