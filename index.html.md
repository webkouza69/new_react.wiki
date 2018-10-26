<!DOCTYPE html>
<html lang="jp">
<head>
	<meta charset="UTF-8">
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
	<meta http-equiv="X-UA-Compatible" content="ie=edge">
	<link rel="stylesheet" href="graph.css">
	<script src="graphWeight.js"></script>
	<script src="graphHabit.js"></script>
	<script src="graphStep.js"></script>
	<script src="graphPressure.js"></script>
	<script src="graphEvent.js"></script>
	<script src="graphTestdata.js"></script>
	<title>Graph</title>
</head>
<body>

<div class="header">
	<div class="graphTab">
		<span class="selected">日</span>
		<span>週</span>
	</div>
	<img src="./info.png" class="btnInfo">
</div>

<div class="dateArea">
	<div>10/18 - 11/2</div>
	<span class="prev"></span>
	<span class="next"></span>
</div>

<div class="graphWrap">
	<div class="graphWeightArea graphArea">
		<canvas id="graphWeight"></canvas>
		<div class="dataPanel">
				<div><img src="morning.png"><span id="weight_m"></span>kg</div>
				<div><img src="night.png"><span id="weight_n"></span>kg</div>
				<span class="allow"></span>
		</div>
	</div>

	<div class="graphHabitArea graphArea">
		<canvas id="graphHabit"></canvas>
	</div>

	<div class="graphStepArea graphArea">
		<canvas id="graphStep"></canvas>
		<div class="dataPanel">
				<div><span id="step"></span>歩</div>
				<span class="allow"></span>
		</div>		
	</div>

	<div class="graphPressureArea graphArea">
		<canvas id="graphPressure"></canvas>
		<div class="dataPanel">
				<div><img src="morning.png"><span id="sys_m">133</span>/<span id="dia_m">88</span>mmHg</div>
				<div><img src="night.png"><span id="sys_n">131</span>/<span id="dia_n">79</span>mmHg</div>
				<span class="allow"></span>
		</div>		
	</div>

	<div class="selectedDate"></div>
</div>

<!--仮フッター-->
<footer></footer>

	<script>
		// Global
		let sep = 16;	// 日グラフ = 16, 週グラフ = 14
		let vertical = [];
		let blue = "#6BADDB";
		let lightBlue = "#03B9F8";
		let scaleColor = "#ccc";
		let gw = 0;		//グラフの1日の幅 px
		let wgLeft = 0;	// グラフ本体の始まり px
		onload = function() {
			drawWeight();
			drawHabit();
			drawStep();
			drawPressure();
		};
	</script>
</body>
</html>