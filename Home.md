web前端基础

标签

  ol                           	无序列表                     
  ul                           	有序列表                     
  b   strong                   	加粗                       
  hr                           	下划线                      
  i    font                    	倾斜       字体              
  tr      td                   	行           列            
  target="_blank"              	跳转到空白页                   
  table      border       rules	表格        边框      表格的全体实现
  height  width                	高和宽                      
  colspan   rowspan            	横向     竖向         合并表    

表格

table 表格标签	caption 表格标题	 thead 表头行标签

border  边框 cellspacing 单元格间距  cellspadding单元格于内容之间的间距  rules =”cols“显示竖线

rules=”rows“显示横线 rules=”all“横竖线都显示

tbody 表格的主题部分

align 对齐方式  （left center right）valign 垂直对齐方式（top上部 center中间 bottom底部）

background 可以写在td中不能写在tr中

css样式

选择器

id选择器 >类选择器>标签选择器<优先级>

    标签{属性：属性内容;}    #{ 属性：属性内容;}    .{ 属性：属性内容;}  

     p{
    	color:red;
     }
     .a1{
    	color:blue;
     }
     #a2{
    	color:green;
     }
     
    </style>
     </head>
     <body>
    	<p>这就是css样式吗？</p>
    	<p class="a1">类选择器  </p>
    	<p>标签选择器</p>
    	<p id="a2">id选择器</p>

文字阴影效果

    color:rgb(0,10,10);/*文字的颜色   不带font   rgb（0-250，0-250，0-250）*/
    font-size:30px;/*字体的大小*/
    font-family:隶书;/*字体的类型*/
    font-weight:bold;/*字体加粗*/
    text-shadow:	/*文字阴影效果*/
    	0px -10px 10px rgba(20,230,120,0.6);
    										/*ragba(A,B,C,D)
    										A ：水平方向阴影离文字的距离  正值向右负值向左
    										B ：垂直方向阴影离文字的距离  正值向下负值向上
    										C ：文字阴影的模糊程度  值越小越清晰
    										D ：文字阴影文字透明度（0.0-1.0）值越大越清晰
    										*/

伪类选择器

    a:link{
    	 color:red;	
    }
    a:visited{
    	color:green;
    }
    a:hover{
    	color:yellow;
    }
    a:active{
    	color:purple;
    }
    /*伪类选择器  四种   
    link 未访问时
    visited  以访问时
    hover   鼠标悬浮时
    active  以选中时（顺序不能变）
    */
    /*target="_blank 跳转到新页面*/

边框 文字 背景

     p{ 
    	border:2px solid red; /*边框的总体设置   边框： 宽度 样式 颜色*/
    	width:500px;  /*宽*/
    	height:300px;  /*高*/
    	border-width:5px; /* 边框宽度*/
    	border-style:dashed; /* 边框的样式 solid 实线  dashed 虚线*/
    	border-color:blue;  /*边框颜色*/
    	border-left-width:10px; /*边框的左宽度    left right top  bottom （左 右 上 下）*/
    	border-radius:30px;  /* 边框的圆角 radius  00px 0%（两种方式）*/
    	font-style:italic;  /*字体样式  italic 斜体  */
    	font-family:隶书； /*字体类型*/
    	font-weight:bolder; /* 1，bold 粗的 bolder 更粗的 2，100-900（两种方式）*/
    	text-align:center;  /* 文本居中*/
    	text-indent:2em;  /*文本缩进 em 两个字符*/
    	letter-spacing:5px;  /*字符间距*/
    	line-height:15px; /*行高*/
    	white-space: nowrap;  /*设置是否换行*/
    	text-decoration:line-through;  /*文本修饰 under-line 下划线 over-line 上划线 line-through 贯穿线*/
    	background-color:skyblue;  /* 1.skyblue 2.#006699(二进制) 3.rgb(0-255) a(0-1)*/
    	background-image:url(../蘑菇街/0.png);  /*背景图片 默认下平铺*/
    	background-repeat: no-repeat;  /*背景的平铺方式  no-repeat 不平铺repeat-y y轴平铺 repeat-x x 轴平铺*/
    	background-position:0px 0px;  /*  1. left right center top bottom   2. 坐标的方式 00px  00px 3. 百分比 0%  */
    	background-size:300px 300px;  /*背景的大小*/
    	/*背景的综合写法   background： 背景颜色  背景图片 平铺方式 背景位置/背景大小*/
    	background: pink url(../蘑菇街/1.png) repeat-x 200px 300px/200px 320px;							
    	}
    	a{
    		text-decoration:none;/*超链接下的下划线    none 没有 */
    	}

选择器进阶

      <title>选择器进阶</title>
       <style>
    		/*选择器进阶  并集选择器*/
    		/*h1,h3,h2{
    		color:blue;
    		}*/
    		/* 通配符 全局配置 *   */
    		/*   *{
    		 color:red;
    		}  */
    
    		/* 后代选择器 选择器是所有的后代*/
    		 /*#father div{
    			color:skyblue;	
    		   }  */ 
    		/*子代选择器  选择的是直接后代  >  */
    		#father > p{
    			color:green;
    		  }
    		  /*子代 后代混合使用*/
    		  /* #father div > div{
    			color:yellow;
    		  } */
       </style>
     </head>
     <body>
    	<div id="father">
    		<h1>咋会发给如果还不如</h1>
    		<h3>咋会发给如果还不如</h3>
    		<h5>咋会发给如果还不如</h5>
    		<h2>咋会发给如果还不如</h2>
    		<p>这是第一个段落</p>
    		<div>
    			<p>这是第二个段落</p>
    			<p>这是第三个段落</p>
    			<div>
    				<p>这位是第四个段落</p>
    				<p>这是第五个段落</p>
    			</div>
    		</div>
    	</div>
     </body>

多级列表

    <style>
    		ul{
    			list-style:none;/*去除ul的样式*/
    			padding:0px; /*去除ul的内填充*/
    		}
    		.bb{
    			background-color:skyblue;
    			display:none;/*让子菜单隐藏*/
    		}
    		.cc{
    			background-color:blue;
    			display:none;/*让子菜单隐藏*/
    		}
    		.dd{
    			background-color:pink;
    			display:none;/*让子菜单隐藏*/
    		}
    		.aa li:hover > .bb{ /*当鼠标悬浮在li上时，可以执行ul下的内容*/
    			display:block;/*让子菜单显示*/
    		}
    		.bb li:hover > .cc{
    			display:block;
    		}
    		.cc li:hover > .dd{
    			display:block;
    		}
    		.aa{
    			background:red;
    			width:400px;
    			text-align:center;
    			font-size:35px;
    			letter-spacing:6px;
    			line-height:60px;
    			font-family:隶书;
    			/*margin:0px auto;   *//* 居中*/ 
    		}
      </style>
     </head>
     <body>
     <center>
    	<ul class="aa">
    		<li>人事管理
    			<ul class="bb">
    				<li>添加员工档案
    					<ul class="cc">
    						<li>姓名
    							<ul class="dd">擦 大哥
    								<li>二哥</li>
    							</ul>
    						</li>
    						<li>年龄</li>
    					</ul>
    				 </li>
    			<li>查询员工档案
    				<ul class="cc">
    					<li>姓名</li>
    					<li>年龄</li>
    				</ul>
    			</li>
    			</ul>
    		</li>
    		<li>财务管理
    			<ul class="bb">
    				<li>添加报销单据
    					<ul class="cc">
    						<li>姓名</li>
    						<li>编号</li>
    					</ul>
    				</li>
    				<li>查询月度单据
    					<ul class="cc">
    						<li>姓名</li>
    						<li>编号</li>
    					</ul>
    				</li>
    			</ul>
    		</li>
    		<li>销售管理
    			<ul class="bb">
    				<li>添加销售订单
    					<ul class="cc">
    						<li>姓名</li>
    						<li>工号</li>
    					</ul>
    				</li>
    				<li>查询销售订单
    					<ul class="cc">
    						<li>姓名</li>
    						<li>工号</li>
    					</ul>
    				</li>
    			</ul>
    		</li>
    			</ul> 
    	</center>

盒子模型

    <style>
    		ul{
    			list-style:none;  /* 去除样式 */
    			padding:0px;   /* 去除填充 */
    		}
    		li{
    			width:50px;
    			height:50px;
    			float:left; /* 浮动 */
    			margin-left:20px;  /* 左外边距  只改变盒子的位置 */
    			padding:40px;   /* 内填充  只改变盒子的大小 */
    		}
    		div{
    			border:1px solid blue;
    			width:500px;
    			height:300px;
    			float:left;
    			margin:20px 40px 60px 80px;   /* 上右下左的顺序 */
    			padding:20px 40px 60px 80px;  /* 上右下左的顺序 */
    		}
    	</style>
    	<ul>
    		<li><a href="#">百度</a></li>
    		<li><a href="#">百度</a></li>
    		<li><a href="#">百度</a></li>
    		<li><a href="#">百度</a></li>
    	</ul>
    	<div>
    		咱俩会嘎嘎八万八v哦i奴嘎哈的高频
    	</div>
    	<div>
    		爱国热火安备发表如果让微博
    	</div>

动画延迟

    <style>
    	ul{
    		list-style:none;/* 去除样式 */
    		padding:0px;/* 去除列表填充 */
    	}
    	.aa{
    		height:0px;
    		overflow:hidden; /* overflow溢出部分 hidden 隐藏 */
    		transition:10s; /* 动画的延迟 transition */
    	}
        .bb:hover .aa{
    		height:300px;
    	}
       </style>
     </head>
     <body>
    	<ul class="bb">
    		<li >美女1
    			<ul class="aa">
    				<li><img src="../图片/001.png"  height="300px">
    				</li>
    			</ul>
    		</li>
    	</ul>
    	<ul class="bb">
    		<li>美女2
    			<ul class="aa">
    				<li><img src="../图片/002.png" height="300px"></li>
    			</ul>
    		</li>
    	</ul>
    	<ul class="bb">
    		<li>美女3
    			<ul class="aa">
    				<li><img src="../图片/003.png" height="300px"></li>
    			</ul>
    		</li>
    	</ul>
     </body>

浮动

    <style>
    	div{
    		border:1px solid blue;
    		width:300px;
    		height:500px;
    		overflow:auto;/* overflow 溢出部分  hidden 隐藏  auto 显示 */
    		/* transition:5s; 动画的延迟 */
    	}
    	span{
    		font-size:5px;
    		color:red;
    		font-weight:bold;
    		float:right;  /* 浮动 文字环绕 */
    	}
    	img{
    		float:left;
    	}
    	.aa{
    		float:left;
    	}
    	.bb{
    		float:left;
    	}
     </style>
     <body>
    	<div class="aa">
    		<span>案发当晚</span> <img src="../图片/001.png" width="50px height=""50px">十分士大夫第三个萨格案发当晚十分士大夫第三个萨格案发当晚十分士大夫第三个萨格案发当晚十分士大夫第三个萨格案发当晚十分士大夫第三个萨格案发当晚十分士大夫第三个萨格案发当晚十分士大夫第三个萨格案发当晚十分士大夫第三个萨格案发当晚十分士大夫第三个萨格
    	</div>
    	<div class="bb">发发发啊发</div>
     </body>



