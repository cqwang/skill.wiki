<ul>
	<li>
		<h2>1&nbsp;架构</h2>
		<ul>
			<li><a href="https://github.com/cqwang/fly/wiki/%E6%9E%B6%E6%9E%84%E6%BC%AB%E8%B0%88" target="_blank">架构漫谈</a></li>
			<li><a href="https://github.com/cqwang/fly/wiki/%E6%9E%B6%E6%9E%84%E8%AE%BE%E8%AE%A1" target="_blank">架构设计</a></li>
			<li><a href="https://github.com/cqwang/fly/wiki/%E8%AE%BE%E8%AE%A1%E5%8E%9F%E5%88%99" target="_blank">设计原则</a></li>
			<li><a href="https://github.com/cqwang/fly/wiki/%E8%AE%BE%E8%AE%A1%E6%A8%A1%E5%BC%8F" target="_blank">设计模式</a></li>
			<li><a href="https://github.com/cqwang/fly/wiki/%E5%88%86%E5%B8%83%E5%BC%8F%E6%A0%B8%E5%BF%83%E6%80%9D%E6%83%B3" target="_blank">分布式核心思想</a></li>
			<li><a href="https://github.com/cqwang/fly/wiki/IPC" target="_blank">IPC</a></li>
			<li><a href="https://github.com/cqwang/fly/wiki/UML" target="_blank">UML</a></li>
		</ul>
	</li>
	<li>
		<h2>2&nbsp;问题界定</h2>
		<p>架构师的职责之一，是发现问题、界定问题，然后才是解决问题。</p>
		<p>使用性能分析工具模拟，或Windbg进行dump分析，截止目前，已经界定和解决了几十个比较严重的生产问题，还算是经验丰富了，不过真多东西真心需要慢慢琢磨。</p>
		<ul>
			<li><a href="http://www.cnblogs.com/LoveOfPrince/p/6653341.html" target="_blank">Windbg DUMP分析（原创汇总）</a></li>
			<li><a href="http://www.cnblogs.com/LoveOfPrince/p/6991054.html" target="_blank">高CPU、数据库无法读写的真凶</a></li>
			<li><a href="http://www.cnblogs.com/LoveOfPrince/p/6032523.html" target="_blank">记一次内存泄漏DUMP分析</a></li>
		</ul>
	</li>
	<li>
		<h2 class="branch">3.&nbsp;分层</h2>
		<ul>
			<li><a href="https://github.com/cqwang/fly/wiki/%E6%95%B0%E6%8D%AE%E6%8C%81%E4%B9%85%E5%B1%82" target="_blank">数据持久层</a></li>
			<li><a href="https://github.com/cqwang/fly/wiki/%E6%95%B0%E6%8D%AE%E4%BB%93%E5%82%A8%E5%B1%82" target="_blank">数据仓储层</a></li>
			<li><a href="https://github.com/cqwang/fly/wiki/%E6%95%B0%E6%8D%AE%E7%BC%93%E5%AD%98%E5%B1%82" target="_blank">数据缓存层</a></li>
			<li><a href="https://github.com/cqwang/fly/wiki/%E4%B8%9A%E5%8A%A1%E9%A2%86%E5%9F%9F%E5%B1%82" target="_blank">业务领域层</a></li>
			<li><a href="https://github.com/cqwang/fly/wiki/%E7%94%A8%E6%88%B7%E7%95%8C%E9%9D%A2%E5%B1%82" target="_blank">用户界面层</a></li>
		</ul>
	</li>
	<li>
		<h2 class="branch">4.&nbsp;编程语言</h2>
		<p>语言，通俗说只是一种人和计算机沟通的方式，类比现实中的汉语、英语等。</p>
		<p>前前后后学过C/C++/Java/C#/Powershell/SQL/Python，在学校是自学的Java当时感觉挺好的，结果第一份工作却是用C#，直接导致现在想做架构的时候，看招聘要求上好多都是JAVA技术背景N年，略微有点心塞。</p>
		<p>不过语言的本质是相同的，只要有安全、合适的应用环境，换一种语言应该也是信手拈来吧（不过有些坑还是要走过才知道的）,比如学习python前前后后累计小时数也就一个星期，毕竟语言的设计就是为了人机的交互，规则都是相通的。</p>
		<ul>
			<li><a href="https://github.com/cqwang/fly/wiki/%E8%AF%AD%E8%A8%80%E5%9F%BA%E7%A1%80" target="_blank">语言基础</a></li>
			<li><a href="https://github.com/cqwang/fly/wiki/%E9%A2%84%E5%AE%9A%E4%B9%89%E7%B1%BB%E5%9E%8B" target="_blank">预定义类型</a></li>
			<li><a href="https://github.com/cqwang/fly/wiki/%E6%96%B9%E6%B3%95%E5%A7%94%E6%89%98" target="_blank">方法委托</a></li>
			<li><a href="https://github.com/cqwang/fly/wiki/%E6%B3%9B%E5%9E%8B%E9%9B%86%E5%90%88" target="_blank">泛型集合</a></li>
			<li><a href="https://github.com/cqwang/fly/wiki/%E5%BC%82%E5%B8%B8%E5%A4%84%E7%90%86" target="_blank">异常处理</a></li>
			<li><a href="https://github.com/cqwang/fly/wiki/%E9%9D%A2%E5%90%91%E5%AF%B9%E8%B1%A1" target="_blank">面向对象</a></li>
			<li><a href="https://github.com/cqwang/fly/wiki/%E7%BA%BF%E7%A8%8B%E6%A8%A1%E5%9E%8B" target="_blank">线程模型</a></li>
			<li><a href="https://github.com/cqwang/fly/wiki/.Net-Framework" target="_blank">.Net&nbsp;Framework</a></li>
			<li><a href="https://github.com/cqwang/fly/wiki/%E7%A8%8B%E5%BA%8F%E9%9B%86" target="_blank">程序集</a></li>
			<li><a href="https://github.com/cqwang/fly/wiki/%E7%A8%8B%E5%BA%8F%E5%9F%9F" target="_blank">程序域</a></li>
			<li><a href="https://github.com/cqwang/fly/wiki/%E5%AD%98%E5%82%A8%E5%88%86%E9%85%8D" target="_blank">存储分配</a></li>
			<li><a href="https://github.com/cqwang/fly/wiki/%E5%8F%8D%E5%B0%84%E5%8F%8A%E4%BC%98%E5%8C%96" target="_blank">反射及优化</a></li>
		</ul>
	</li>
	<li>
		<h2 class="branch">5.&nbsp;数据结构和算法</h2>
		<p>这块知识，大多是在大学里做ACM竞赛相关的创新项目时整理的，后来慢慢的补充和完善，偶尔翻翻也不错，开阔一下思路，或许以后有机器学习或深度学习工作方向的平台，也是不错的基础。</p>
		<ul>
			<li><a href="https://github.com/cqwang/fly/wiki/%E6%95%B0%E8%AE%BA" target="_blank">数论</a></li>
			<li><a href="https://github.com/cqwang/fly/wiki/%E8%AE%A1%E7%AE%97%E5%87%A0%E4%BD%95" target="_blank">计算几何</a></li>
			<li><a href="https://github.com/cqwang/fly/wiki/%E7%BA%BF%E6%80%A7%E7%BB%93%E6%9E%84" target="_blank">线性结构</a></li>
			<li><a href="https://github.com/cqwang/fly/wiki/%E6%A0%91" target="_blank">树</a></li>
			<li><a href="https://github.com/cqwang/fly/wiki/%E5%9B%BE" target="_blank">图</a></li>
			<li><a href="https://github.com/cqwang/fly/wiki/%E5%8A%A8%E6%80%81%E8%A7%84%E5%88%92" target="_blank">动态规划</a></li>
			<li><a href="https://github.com/cqwang/fly/wiki/%E6%8E%92%E5%BA%8F" target="_blank">排序</a></li>
		</ul>
	</li>
</ul>