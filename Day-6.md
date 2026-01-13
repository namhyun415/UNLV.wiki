<html>
<body>
<!--StartFragment--><h1 data-start="181" data-end="225">Day 6 – Embedded Machine Learning Practice</h1>
<h2 data-start="227" data-end="246">Day 6 Activities</h2>
<h3 data-start="248" data-end="267">Data Collection</h3>
<p data-start="268" data-end="565">In this session, motion data were collected using the <strong data-start="322" data-end="339">M5Stack Core2</strong> device.<br data-start="347" data-end="350">
A total of <strong data-start="361" data-end="394">five different motion classes</strong> were recorded using the IMU sensors (accelerometer and gyroscope).<br data-start="461" data-end="464">
All raw signals were preprocessed with smoothing and noise filtering before being saved for analysis.</p>
<p data-start="567" data-end="599"><strong data-start="567" data-end="599">Collected Files (5 Classes):</strong></p>
<ul data-start="600" data-end="823">
<li data-start="600" data-end="646">
<p data-start="602" data-end="646"><code data-start="602" data-end="610">SP.csv</code> : Static posture (SP) motion data</p>
</li>
<li data-start="647" data-end="697">
<p data-start="649" data-end="697"><code data-start="649" data-end="658">SRR.csv</code> : Short repetitive motion (SRR) data</p>
</li>
<li data-start="698" data-end="737">
<p data-start="700" data-end="737"><code data-start="700" data-end="709">run.csv</code> : Running motion IMU data</p>
</li>
<li data-start="738" data-end="778">
<p data-start="740" data-end="778"><code data-start="740" data-end="750">walk.csv</code> : Walking motion IMU data</p>
</li>
<li data-start="779" data-end="823">
<p data-start="781" data-end="823"><code data-start="781" data-end="791">wave.csv</code> : Hand waving motion IMU data</p>
</li>
</ul>
<hr data-start="825" data-end="828">
<h3 data-start="830" data-end="849">Data Processing</h3>
<p data-start="850" data-end="1040">To analyze the collected <strong data-start="875" data-end="899">time-series IMU data</strong>, a <strong data-start="903" data-end="925">1-second windowing</strong> technique was applied.<br data-start="948" data-end="951">
For each window, statistical features were extracted to represent motion characteristics.</p>
<p data-start="1042" data-end="1065"><strong data-start="1042" data-end="1065">Extracted Features:</strong></p>
<ul data-start="1066" data-end="1144">
<li data-start="1066" data-end="1074">
<p data-start="1068" data-end="1074">Mean</p>
</li>
<li data-start="1075" data-end="1097">
<p data-start="1077" data-end="1097">Standard Deviation</p>
</li>
<li data-start="1098" data-end="1119">
<p data-start="1100" data-end="1119">Minimum / Maximum</p>
</li>
<li data-start="1120" data-end="1144">
<p data-start="1122" data-end="1144">RMS (Root Mean Square)</p>
</li>
</ul>
<p data-start="1146" data-end="1237">The general form of the linear model used to describe feature relationships is shown below:</p>
<span class="katex-display"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>y</mi><mo>=</mo><msub><mi>β</mi><mn>0</mn></msub><mo>+</mo><msub><mi>β</mi><mn>1</mn></msub><mo>⋅</mo><msub><mi>x</mi><mn>1</mn></msub><mo>+</mo><msub><mi>β</mi><mn>2</mn></msub><mo>⋅</mo><msub><mi>x</mi><mn>2</mn></msub></mrow><annotation encoding="application/x-tex">y = \beta_0 + \beta_1 \cdot x_1 + \beta_2 \cdot x_2</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut"></span><span class="mord mathnormal">y</span><span class="mspace"></span><span class="mrel">=</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord"><span class="mord mathnormal">β</span><span class="msupsub"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="sizing reset-size6 size3 mtight"><span class="mord mtight">0</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span></span><span class="mspace"></span><span class="mbin">+</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord"><span class="mord mathnormal">β</span><span class="msupsub"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="sizing reset-size6 size3 mtight"><span class="mord mtight">1</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span></span><span class="mspace"></span><span class="mbin">⋅</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord"><span class="mord mathnormal">x</span><span class="msupsub"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="sizing reset-size6 size3 mtight"><span class="mord mtight">1</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span></span><span class="mspace"></span><span class="mbin">+</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord"><span class="mord mathnormal">β</span><span class="msupsub"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="sizing reset-size6 size3 mtight"><span class="mord mtight">2</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span></span><span class="mspace"></span><span class="mbin">⋅</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord"><span class="mord mathnormal">x</span><span class="msupsub"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="sizing reset-size6 size3 mtight"><span class="mord mtight">2</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span></span></span></span></span></span>
<p data-start="1298" data-end="1443">To visualize high-dimensional feature distributions, <strong data-start="1351" data-end="1389">Principal Component Analysis (PCA)</strong> was applied, reducing the data to a 2D feature space.</p>
<hr data-start="1445" data-end="1448">
<h2 data-start="1450" data-end="1492">Results for Machine Learning Frameworks</h2>
<p data-start="1494" data-end="1674">Multiple machine learning models were evaluated using the <strong data-start="1552" data-end="1602">five motion classes (SP, SRR, run, walk, wave)</strong>.<br data-start="1603" data-end="1606">
The classification accuracy on the test dataset is summarized below.</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Algorithm | Accuracy
-- | --
Decision Tree | 100.00%
Random Forest | 100.00%
SVM | 100.00%
MLP Neural Network | 100.00%
MLP-BP Neural Network | 99.04%

</div></div>
<hr data-start="1877" data-end="1880">
<h3 data-start="1882" data-end="1931">SVM Decision Region Visualization (PCA Space)</h3>
<p data-start="1932" data-end="2170">The figure below illustrates the <strong data-start="1965" data-end="2007">decision regions of the SVM classifier</strong> in the 2D PCA space.<br data-start="2028" data-end="2031">
Each colored region represents the predicted class area, showing clear separation among<br data-start="2118" data-end="2121">
<strong data-start="2121" data-end="2153">SP, SRR, run, walk, and wave</strong> motion patterns.</p>
<p data-start="2172" data-end="2247"><div></div></p>
<hr data-start="2249" data-end="2252">
<h3 data-start="2254" data-end="2285">Decision Tree Visualization</h3>
<p data-start="2286" data-end="2499">To better understand the classification logic, the structure of the <strong data-start="2354" data-end="2377">Decision Tree model</strong> was visualized.<br data-start="2393" data-end="2396">
This representation shows how extracted features are used to split and classify different motion types.</p>
<p data-start="2501" data-end="2561"><div></div></p>
<hr data-start="2563" data-end="2566">
<h3 data-start="2568" data-end="2595">Learning Curve (MLP-BP)</h3>
<p data-start="2596" data-end="2730">The following graph shows the <strong data-start="2626" data-end="2665">loss variation over training epochs</strong> during the backpropagation process of the MLP-BP neural network.</p><!--EndFragment-->
</body>
</html>
<img width="1280" height="960" alt="KakaoTalk_20260113_153741989" src="https://github.com/user-attachments/assets/fb24b68e-4edb-4d73-9d81-8794a7e69359" />
<img width="1280" height="960" alt="KakaoTalk_20260113_153741989_01" src="https://github.com/user-attachments/assets/e522b957-9483-4ff0-afcc-1c25ffa3ef05" />

<img width="4400" height="2000" alt="KakaoTalk_20260113_153741989_06" src="https://github.com/user-attachments/assets/4abb5890-1999-4a2f-9df5-e5ec35d7be46" />


<img width="1600" height="1200" alt="KakaoTalk_20260113_153741989_05" src="https://github.com/user-attachments/assets/f1062137-3410-4178-8225-a7c22d5291b9" />
