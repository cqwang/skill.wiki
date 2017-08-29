<!DOCTYPE html>
<html lang="zh-cn">

	<head>
		<meta charset="utf-8" />
		<meta name="viewport" content="width=device-width, initial-scale=1" />
		<title>码农的收获季-知识结构整理</title>
		<style>
			#body
			{
				overflow-y: scroll;
				font-family: "微软雅黑";
				font-size:15px; 
				line-height:25px;
			}
			
			.cqwangtree li {position: relative;margin-left: -15px;list-style: none;}
			.cqwangtree li .leaf{margin-left: -18px !important;}
			.cqwangtree li .leaf{background:url(http://files.cnblogs.com/files/LoveOfPrince/leafme.bmp) no-repeat;color: #002446;padding-left: 21px;text-decoration:none;display: block; height: 48px;}
			.cqwangtree li input{position: absolute;left: 0;margin-left: 0;opacity: 0;z-index: 2;cursor: pointer;top: 0;height:50px; width:100%;}
			.cqwangtree input + ol{display: none;}
			.cqwangtree input + ol > li { height: 0; overflow: hidden; margin-left: -14px !important; padding-left: 1px; } 
			.cqwangtree li .branch {cursor: pointer;display: block;padding-left: 17px;padding-bottom:20px; background: url(http://files.cnblogs.com/files/LoveOfPrince/branchme.bmp) no-repeat 0px 1px;}
			.cqwangtree input:checked + ol {margin: -22px 0 0 -44px;padding:27px 0 0 80px;height: auto;display: block;}
			.cqwangtree input:checked + ol > li { height: auto;}
			.cqwangtree a { text-decoration:none;}
		</style>
	</head>

	<body>
		<div>
			<p>本文来自我的原始博客：http://www.cnblogs.com/LoveOfPrince/p/7412680.html</p>
			<ol class="cqwangtree">
				<li>
					<h2 class="branch">1.&nbsp;架构</h2>
					<input type="checkbox" checked="checked" />
					<ol>
						<li>
							<p>相关分享：</p>
							<p><a href="http://www.cnblogs.com/LoveOfPrince/p/6336472.html" target="_blank">计算密集型分布式内存存储和运算平台架构</a></p>
							<p><a href="http://www.cnblogs.com/LoveOfPrince/p/6323116.html" target="_blank">接口性能分析与优化</a></p>
						</li>
						<li>
							<h3 class="branch">1.1&nbsp;架构漫谈</h3>
							<input type="checkbox" />
							<ol>
								<li>
									<h4 class="leaf">1.1.1&nbsp;架构的定义</h4>
								</li>
								<li>
									<h4 class="branch">1.1.2&nbsp;技术的识别、改进和发明</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">1.1.2.1&nbsp;软件仓库</h5>
											<p>Nuget</p>
										</li>
										<li>
											<h5 class="leaf">1.1.2.1&nbsp;代码仓库</h5>
											<p>Git、TFS等。</p>
										</li>
										<li>
											<h5 class="leaf">1.1.2.1&nbsp;数据库</h5>
											<p>MySQL、SQLServer、MongoDB等，HDFS还没有实战过。</p>
										</li>
										<li>
											<h5 class="leaf">1.1.2.2&nbsp;日志系统</h5>
										</li>
										<li>
											<h5 class="leaf">1.1.2.3&nbsp;作业调度</h5>
											<p>Quartz.Net</p>
										</li>
										<li>
											<h5 class="leaf">1.1.2.4&nbsp;消息队列</h5>
											<p>MSMQ、ActiveMQ等。</p>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="leaf">1.1.3&nbsp;系统边界划分和任务切分</h4>
								</li>
								<li>
									<h4 class="leaf">1.1.4&nbsp;团队组织结构</h4>
								</li>
							</ol>
						</li>
						<li>
							<h3 class="branch">1.2&nbsp;架构设计</h3>
							<p>好的架构，就要适应现有和未来一段时间内业务发展的需要，之后才是成本问题。</p>
							<p>一般大的公司都有专门的架构组，小的公司会有一些兼职的架构师，除了日常工作，还要有定位、解决一些关键性的问题的能力，或者选/造轮子o(*￣︶￣*)o。</p>
							<input type="checkbox" />
							<ol>
								<li>
									<h4 class="branch">1.2.1&nbsp;架构的演变</h4>
									<p>相关分享：<a href="http://www.cnblogs.com/LoveOfPrince/p/6336472.html" target="_blank">计算密集型分布式内存存储和运算平台架构</a></p>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">1.2.1.1&nbsp;All In One</h5>
										</li>
										<li>
											<h5 class="leaf">1.2.1.2&nbsp;LAMP</h5>
										</li>
										<li>
											<h5 class="leaf">1.2.1.3&nbsp;MVC</h5>
										</li>
										<li>
											<h5 class="leaf">1.2.1.4&nbsp;读写分离、缓存服务器</h5>
										</li>
										<li>
											<h5 class="leaf">1.2.1.5&nbsp;分布式解决方案</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">1.2.2&nbsp;服务重构</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">1.2.2.1&nbsp;解耦</h5>
										</li>
										<li>
											<h5 class="leaf">1.2.2.2&nbsp;分组</h5>
										</li>
										<li>
											<h5 class="leaf">1.2.2.3&nbsp;扩展</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">1.2.3&nbsp;代码重构</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">1.2.3.2&nbsp;原则</h5>
											<p>做正确的事：保证代码业务逻辑的正确性，可惜很多人这点都做不到。</p>
											<p>做简单的事：接口、领域等在设计时要保证职责单一，然而现实却是一丢丢的看不懂功能代码，比如一个语句中连续使用了七八个三元运算符，看一眼整个人都不好了。</p>
											<p>不做多余的事：比如调用一个复杂的接口，只为活的其中的一小块功能或数据，明显设计上是有问题的，增加了额外的耗费。</p>
											<p>不重复做：同样的事情做了多次，相关分享：<a href="http://www.cnblogs.com/LoveOfPrince/p/6323116.html" target="_blank">接口性能分析与优化</a>。</p>
											<p>不急着做：比如懒加载方式，真正用到的时候才去创建。</p>
										</li>
										<li>
											<h5 class="leaf">1.2.3.3&nbsp;方法</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">1.2.4&nbsp;负载均衡</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">1.2.4.1&nbsp;请求分发方式分类</h5>
										</li>
										<li>
											<h5 class="leaf">1.2.4.2&nbsp;技术分类</h5>
										</li>
										<li>
											<h5 class="leaf">1.2.4.3&nbsp;负载均衡器</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="leaf">1.2.5&nbsp;数据倾斜</h4>
								</li>
							</ol>
						</li>
						<li>
							<h3 class="branch">1.3&nbsp;设计原则</h3>
							<input type="checkbox" />
							<ol>
								<li>
									<h4 class="leaf">1.3.1&nbsp;单一职责原则</h4>
								</li>
								<li>
									<h4 class="leaf">1.3.2&nbsp;开闭原则</h4>
								</li>
								<li>
									<h4 class="leaf">1.3.3&nbsp;里氏代换原则</h4>
								</li>
								<li>
									<h4 class="leaf">1.3.4&nbsp;依赖倒置原则</h4>
								</li>
								<li>
									<h4 class="leaf">1.3.5&nbsp;接口隔离原则</h4>
								</li>
								<li>
									<h4 class="leaf">1.3.6&nbsp;合成复用原则</h4>
								</li>
								<li>
									<h4 class="leaf">1.3.7&nbsp;迪米特法则</h4>
								</li>
							</ol>
						</li>
						<li>
							<h3 class="branch">1.4&nbsp;设计模式</h3>
							<input type="checkbox" />
							<ol>
								<li>
									<h4 class="leaf">1.4.1&nbsp;单例模式</h4>
								</li>
								<li>
									<h4 class="leaf">1.4.2&nbsp;简单工厂模式</h4>
								</li>
								<li>
									<h4 class="leaf">1.4.3&nbsp;工厂方法模式</h4>
								</li>
								<li>
									<h4 class="leaf">1.4.4&nbsp;抽象工厂模式</h4>
								</li>
								<li>
									<h4 class="leaf">1.4.5&nbsp;建造者模式</h4>
								</li>
								<li>
									<h4 class="leaf">1.4.6&nbsp;原型模式</h4>
								</li>
								<li>
									<h4 class="leaf">1.4.7&nbsp;组合模式</h4>
								</li>
								<li>
									<h4 class="leaf">1.4.8&nbsp;适配器模式</h4>
								</li>
								<li>
									<h4 class="leaf">1.4.9&nbsp;桥接模式</h4>
								</li>
								<li>
									<h4 class="leaf">1.4.10&nbsp;装饰者模式</h4>
								</li>
								<li>
									<h4 class="leaf">1.4.11&nbsp;外观模式</h4>
								</li>
								<li>
									<h4 class="leaf">1.4.12&nbsp;享元模式</h4>
								</li>
								<li>
									<h4 class="leaf">1.4.13&nbsp;代理模式</h4>
								</li>
								<li>
									<h4 class="leaf">1.4.14&nbsp;职责链模式</h4>
								</li>
								<li>
									<h4 class="leaf">1.4.15&nbsp;命令模式</h4>
								</li>
								<li>
									<h4 class="leaf">1.4.16&nbsp;解释器模式</h4>
								</li>
								<li>
									<h4 class="leaf">1.4.17&nbsp;迭代器模式</h4>
								</li>
								<li>
									<h4 class="leaf">1.4.18&nbsp;中介者模式</h4>
								</li>
								<li>
									<h4 class="leaf">1.4.19&nbsp;备忘录模式</h4>
								</li>
								<li>
									<h4 class="leaf">1.4.20&nbsp;观察者模式</h4>
								</li>
								<li>
									<h4 class="leaf">1.4.21&nbsp;状态模式</h4>
								</li>
								<li>
									<h4 class="leaf">1.4.22&nbsp;策略模式</h4>
								</li>
								<li>
									<h4 class="leaf">1.4.23&nbsp;模板方法模式</h4>
								</li>
							</ol>
						</li>
						<li>
							<h3 class="branch">1.5&nbsp;分布式核心思想</h3>
							<p>减少资源开销、避免资源争夺，是海量数据处理要考虑的关键问题。</p>
							<input type="checkbox" />
							<ol>
								<li>
									<h4 class="leaf">1.5.1&nbsp;CAP</h4>
								</li>
								<li>
									<h4 class="leaf">1.5.2&nbsp;NWR</h4>
								</li>
								<li>
									<h4 class="leaf">1.5.3&nbsp;资源开销</h4>
								</li>
								<li>
									<h4 class="leaf">1.5.4&nbsp;资源争夺</h4>
								</li>
								<li>
									<h4 class="leaf">1.5.5&nbsp;海量数据处理</h4>
								</li>
							</ol>
						</li>
						<li>
							<h3 class="branch">1.6&nbsp;IOC/AOP</h3>
							<input type="checkbox" />
							<ol>
								<li>
									<h4 class="leaf">1.6.1&nbsp;IOC</h4>
								</li>
								<li>
									<h4 class="leaf">1.6.2&nbsp;AOP</h4>
									<p>日志记录的方式，其实大都不是真正的AOP，或者说没有没要做到这种级别。</p>
								</li>
							</ol>
						</li>
						<li>
							<h3 class="branch">1.7&nbsp;IPC</h3>
							<input type="checkbox" />
							<ol>
								<li>
									<h4 class="leaf">1.7.1&nbsp;概念</h4>
								</li>
								<li>
									<h4 class="branch">1.7.2&nbsp;模式</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">1.7.2.1&nbsp;单播</h5>
										</li>
										<li>
											<h5 class="leaf">1.7.2.2&nbsp;组播</h5>
										</li>
										<li>
											<h5 class="leaf">1.7.2.3&nbsp;广播</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">1.7.3&nbsp;协议</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">1.7.3.1&nbsp;ISO/OSI</h5>
										</li>
										<li>
											<h5 class="branch">1.7.3.2&nbsp;TCP/IP</h5>
											<input type="checkbox" />
											<ol>
												<li>
													<h6 class="leaf">1.7.3.2.1&nbsp;三次握手</h6>
												</li>
												<li>
													<h6 class="leaf">1.7.3.2.2&nbsp;四次挥手</h6>
												</li>
												<li>
													<h6 class="leaf">1.7.3.2.3&nbsp;粘包</h6>
												</li>
												<li>
													<h6 class="leaf">1.7.3.2.4&nbsp;分包</h6>
												</li>
											</ol>
										</li>
										<li>
											<h5 class="branch">1.7.3.3&nbsp;HTTP</h5>
											<input type="checkbox" />
											<ol>
												<li>
													<h6 class="leaf">1.7.3.3.1&nbsp;HttpRequestBase</h6>
												</li>
												<li>
													<h6 class="leaf">1.7.3.3.2&nbsp;Method</h6>
												</li>
												<li>
													<h6 class="leaf">1.7.3.3.3&nbsp;Content-Type</h6>
												</li>
												<li>
													<h6 class="leaf">1.7.3.3.4&nbsp;Charset</h6>
												</li>
												<li>
													<h6 class="leaf">1.7.3.3.5&nbsp;Status</h6>
												</li>
											</ol>
										</li>
										<li>
											<h5 class="leaf">1.7.3.4&nbsp;HTTPS</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="leaf">1.7.4&nbsp;ASP.NET MVC</h4>
								</li>
								<li>
									<h4 class="leaf">1.7.5&nbsp;WebAPI</h4>
								</li>
							</ol>
						</li>
						<li>
							<h3 class="leaf">1.8&nbsp;UML</h3>
							<p>UML一般用于技术文档，比如在领域驱动设计中产品、开发、测试、专家之间沟通的方式。</p>
							<input type="checkbox" />
							<ol>
								<li>
									<h4 class="leaf">1.8.1&nbsp;用例图</h4>
								</li>
								<li>
									<h4 class="leaf">1.8.2&nbsp;类图</h4>
								</li>
								<li>
									<h4 class="leaf">1.8.3&nbsp;流程图</h4>
								</li>
								<li>
									<h4 class="leaf">1.8.4&nbsp;时序图</h4>
								</li>
							</ol>
						</li>
					</ol>
				</li>
				<li>
					<h2 class="branch">2.&nbsp;问题界定</h2>
					<input type="checkbox" checked="checked" />
					<ol>
						<li>
							<p>相关分享：</p>
							<p>
								<a href="http://www.cnblogs.com/LoveOfPrince/p/6653341.html" target="_blank">Windbg DUMP分析（原创汇总）</a>
							</p>
							<p>
								<a href="http://www.cnblogs.com/LoveOfPrince/p/6991054.html" target="_blank">高CPU、数据库无法读写的真凶</a>
							</p>
							<p>
								<a href="http://www.cnblogs.com/LoveOfPrince/p/6032523.html" target="_blank">记一次内存泄漏DUMP分析</a>
							</p>
							<p>架构师的职责之一，是发现问题、界定问题，然后才是解决问题。</p>
							<p>使用性能分析工具模拟，或Windbg进行dump分析，截止目前，已经界定和解决了几十个比较严重的生产问题，还算是经验丰富了，不过真多东西真心需要慢慢琢磨。</p>
							<p>不过百度首页搜索，竟然大多是别人的转载或&ldquo;原创&rdquo;，很是心累，所以后来慢慢的写的分享就少了。</p>
						</li>
					</ol>
				</li>
				<li>
					<h2 class="branch">3.&nbsp;分层</h2>
					<input type="checkbox" checked="checked" />
					<ol>
						<li>
							<p>相关分享：</p>
							<p>
								<a href="http://www.cnblogs.com/LoveOfPrince/p/4180786.html" target="_blank">AutoMapper 创建嵌套对象映射（原创）</a>
							</p>
						</li>
						<li>
							<h3 class="branch">3.1&nbsp;数据持久层</h3>
							<input type="checkbox" />
							<ol>
								<li>
									<h4 class="branch">3.1.1&nbsp;关系型数据库的设计</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">3.1.1.1&nbsp;三范式</h5>
										</li>
										<li>
											<h5 class="leaf">3.1.1.2&nbsp;字段类型</h5>
										</li>
										<li>
											<h5 class="leaf">3.1.1.3&nbsp;编码格式</h5>
										</li>
										<li>
											<h5 class="leaf">3.1.1.4&nbsp;索引</h5>
										</li>
										<li>
											<h5 class="leaf">3.1.1.5&nbsp;读写分离</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">3.1.2&nbsp;关系型数据库保护</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">3.1.2.1&nbsp;安全性控</h5>
											<p>权限控制、数据加密、保证SQL的安全注入。</p>
										</li>
										<li>
											<h5 class="leaf">3.1.2.2&nbsp;完整性控制</h5>
											<p>约束、存储过程、触发器。</p>
										</li>
										<li>
											<h5 class="leaf">3.1.2.3&nbsp;并发访问控制</h5>
											<p>隔离级别、锁、行版本控制。</p>
										</li>
										<li>
											<h5 class="leaf">3.1.2.4&nbsp;数据恢复</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">3.1.3&nbsp;SQL规范及调优</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">3.1.3.1&nbsp;缩小查询范围</h5>
										</li>
										<li>
											<h5 class="leaf">3.1.3.2&nbsp;格式统一</h5>
										</li>
										<li>
											<h5 class="leaf">3.1.3.3&nbsp;简单为美</h5>
										</li>
										<li>
											<h5 class="leaf">3.1.3.4&nbsp;合并SQL</h5>
										</li>
										<li>
											<h5 class="leaf">3.1.3.5&nbsp;减少事务的粒度</h5>
										</li>
									</ol>
								</li>
							</ol>
						</li>
						<li>
							<h3 class="branch">3.2&nbsp;数据仓储层</h3>
							<input type="checkbox" />
							<ol>
								<li>
									<h4 class="branch">3.2.1&nbsp;数据格式</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">3.2.1.1&nbsp;结构化数据</h5>
										</li>
										<li>
											<h5 class="leaf">3.2.1.2&nbsp;半结构化数据</h5>
										</li>
										<li>
											<h5 class="leaf">3.2.1.3&nbsp;非结构化数据</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">3.2.2&nbsp;数据抓取</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">3.2.2.1&nbsp;网页爬虫</h5>
										</li>
										<li>
											<h5 class="leaf">3.2.2.2&nbsp;聚焦爬虫</h5>
										</li>
										<li>
											<h5 class="leaf">3.2.2.3&nbsp;平台接口</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">3.2.3&nbsp;数据库交互</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">3.2.3.1&nbsp;ADO.NET</h5>
										</li>
										<li>
											<h5 class="leaf">3.2.3.2&nbsp;ORM</h5>
											<p>EF算是功能强大的存在了，但是很多时候，在预热和设计模式上都没有被用好。</p>
										</li>
									</ol>
								</li>
							</ol>
						</li>
						<li>
							<h3 class="branch">3.3&nbsp;数据缓存层</h3>
							<p>要高并发、要处理海量数据，离不开缓存。除了上面介绍的分布式缓存的要点，这里再次提到了池的概念，其实应用场景还是蛮多的。</p>
							<p>Memcached、Redis算是用的比较多的了，很多细节需要注意（也许本身人家好好的，结果被用坏了，参考之前的dump分析）</p>
							<input type="checkbox" />
							<ol>
								<li>
									<h4 class="leaf">3.3.1&nbsp;缓存一致性</h4>
								</li>
								<li>
									<h4 class="leaf">3.3.2&nbsp;缓存穿透</h4>
								</li>
								<li>
									<h4 class="leaf">3.3.3&nbsp;并发安全</h4>
								</li>
								<li>
									<h4 class="leaf">3.3.4&nbsp;分布式缓存</h4>
									<p>Redis和Memcached是使用较为广泛的两种，在做压缩和反序列化的时候需要关注一些细节，在存储空间、带宽传输和资源耗费方面控制平衡。</p>
								</li>
							</ol>
						</li>
						<li>
							<h3 class="branch">3.4&nbsp;业务领域层</h3>
							<p>这块属于程序员关注的领域，然而看这一坨坨的功能代码，真不忍心啊，还是要好好玩耍才行。</p>
							<input type="checkbox" />
							<ol>
								<li>
									<h4 class="branch">3.4.1&nbsp;对象模型</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">3.4.1.1&nbsp;PO</h5>
										</li>
										<li>
											<h5 class="leaf">3.4.1.2&nbsp;VO</h5>
										</li>
										<li>
											<h5 class="leaf">3.4.1.3&nbsp;DO</h5>
											<p>贫血模型和充血模型。</p>
										</li>
										<li>
											<h5 class="leaf">3.4.1.4&nbsp;DTO</h5>
										</li>
										<li>
											<h5 class="leaf">3.4.1.5&nbsp;ViewModel</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">3.4.2&nbsp;领域驱动设计</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<p>传统的模型，结构简单，但耦合性太强，维护成本比较高。</p>
											<p>领域驱动设计，强调我们始终聚焦于软件的核心-业务领域模型，而不必关心框架的通信方式、持久化机制等和业务无关的细节。经典的四层架构，上下层依赖：</p>
											<p>还有一种别有新意的架构，DomainModel不会对外部进行任何调用（必要的日志除外），只处理业务规则：</p>
											<p>参考官方的说法，DDD是以一种领域专家、设计人员、开发人员都能理解的通用语言作为相互交流的工具，在交流的过程中发现领域概念，然后将这些概念设计成一个领域模型。但在实际操作中，UML用例图、类图、时序图不是都必须的，重要的是理清业务的边界、状态和规则。</p>
										</li>
									</ol>
								</li>
							</ol>
						</li>
						<li>
							<h3 class="branch">3.5&nbsp;用户界面层</h3>
							<p>常用ASP.NET MVC开发后台或Web网站。此外，因为H5可以直接打包为原生的APP，尽管在性能上有待改进，但对于我这种非专业客户端开发而言，更为通用。</p>
							<p>如何认识美，如何抓住用户心理和习惯，值得考究，也是一门艺术。</p>
							<input type="checkbox" />
							<ol>
								<li>
									<h4 class="leaf">3.5.1&nbsp;层次</h4>
								</li>
								<li>
									<h4 class="leaf">3.5.2&nbsp;时序</h4>
								</li>
								<li>
									<h4 class="leaf">3.5.3&nbsp;展览</h4>
								</li>
								<li>
									<h4 class="leaf">3.5.4&nbsp;凸显</h4>
								</li>
								<li>
									<h4 class="leaf">3.5.5&nbsp;淡化</h4>
								</li>
								<li>
									<h4 class="leaf">3.5.6&nbsp;一致</h4>
								</li>
								<li>
									<h4 class="leaf">3.5.7&nbsp;礼物</h4>
								</li>
								<li>
									<h4 class="leaf">3.5.8&nbsp;优惠</h4>
								</li>
								<li>
									<h4 class="leaf">3.5.9&nbsp;承诺</h4>
								</li>
								<li>
									<h4 class="leaf">3.5.10&nbsp;认同</h4>
								</li>
								<li>
									<h4 class="leaf">3.5.11&nbsp;紧迫感</h4>
								</li>
								<li>
									<h4 class="leaf">3.5.12&nbsp;操作提示</h4>
								</li>
								<li>
									<h4 class="leaf">3.5.13&nbsp;减少单页输入</h4>
								</li>
								<li>
									<h4 class="leaf">3.5.14&nbsp;提供默认值</h4>
								</li>
								<li>
									<h4 class="leaf">3.5.15&nbsp;单行</h4>
								</li>
								<li>
									<h4 class="leaf">3.5.16&nbsp;减少中间页</h4>
								</li>
								<li>
									<h4 class="leaf">3.5.17&nbsp;命令式</h4>
								</li>
								<li>
									<h4 class="leaf">3.5.18&nbsp;习惯</h4>
								</li>
								<li>
									<h4 class="leaf">3.5.19&nbsp;速度</h4>
								</li>
								<li>
									<h4 class="leaf">3.5.20&nbsp;重复</h4>
								</li>
							</ol>
						</li>
					</ol>
				</li>
				<li>
					<h2 class="branch">4.&nbsp;编程语言</h2>
					<p>语言，通俗说只是一种人和计算机沟通的方式，类比现实中的汉语、英语等。</p>
					<p>前前后后学过C/C++/Java/C#/Powershell/SQL/，在学校是自学的Java当时感觉挺好的，结果第一份工作却是用C#，直接导致现在想做架构的时候，看招聘要求上好多都是JAVA技术背景N年，略微有点心塞。</p>
					<p>不过语言的本质是相同的，只要有安全、合适的应用环境，换一种语言应该也是信手拈来吧（不过有些坑还是要走过才知道的）。</p>
					<input type="checkbox" checked="checked" />
					<ol>
						<li>
							<h3 class="branch">4.1&nbsp;语言基础</h3>
							<input type="checkbox" />
							<ol>
								<li>
									<h4 class="leaf">4.1.1&nbsp;标志符及命名规则</h4>
								</li>
								<li>
									<h4 class="leaf">4.1.2&nbsp;编译时常量与运行时常量</h4>
								</li>
								<li>
									<h4 class="branch">4.1.3&nbsp;变量</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">4.1.3.1&nbsp;声明</h5>
										</li>
										<li>
											<h5 class="leaf">4.1.3.2&nbsp;初始化</h5>
										</li>
										<li>
											<h5 class="leaf">4.1.3.3&nbsp;作用域</h5>
										</li>
										<li>
											<h5 class="leaf">4.1.3.4&nbsp;默认值</h5>
										</li>
										<li>
											<h5 class="leaf">4.1.3.5&nbsp;转型</h5>
											<P>值类型互转，引用类型互转，装箱、拆箱。</P>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="leaf">4.1.4&nbsp;注释</h4>
								</li>
								<li>
									<h4 class="leaf">4.1.5&nbsp;命名空间</h4>
								</li>
								<li>
									<h4 class="leaf">4.1.6&nbsp;流程控制</h4>
								</li>
							</ol>
						</li>
						<li>
							<h3 class="branch">4.2&nbsp;预定义类型</h3>
							<p>CTS定义了可在IL中使用的预定义数据类型。</p>
							<input type="checkbox" />
							<ol>
								<li>
									<h4 class="leaf">4.2.1&nbsp;基础类型</h4>
								</li>
								<li>
									<h4 class="leaf">4.2.2&nbsp;结构体</h4>
								</li>
								<li>
									<h4 class="leaf">4.2.3&nbsp;枚举</h4>
								</li>
								<li>
									<h4 class="leaf">4.2.4&nbsp;元组</h4>
								</li>
								<li>
									<h4 class="leaf">4.2.5&nbsp;基类型</h4>
								</li>
								<li>
									<h4 class="branch">4.2.6&nbsp;字符串</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">4.2.6.1&nbsp;连接</h5>
										</li>
										<li>
											<h5 class="leaf">4.2.6.2&nbsp;驻留</h5>
										</li>
										<li>
											<h5 class="leaf">4.2.6.3&nbsp;格式化</h5>
										</li>
										<li>
											<h5 class="leaf">4.2.6.4&nbsp;正则匹配</h5>
										</li>
									</ol>
								</li>
							</ol>
						</li>
						<li>
							<h3 class="branch">4.3&nbsp;方法委托</h3>
							<input type="checkbox" />
							<ol>
								<li>
									<h4 class="branch">4.3.1&nbsp;方法</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">4.3.1.1&nbsp;方法签名</h5>
										</li>
										<li>
											<h5 class="leaf">4.3.1.2&nbsp;方法修饰符</h5>
										</li>
										<li>
											<h5 class="leaf">4.3.1.3&nbsp;扩展方法</h5>
										</li>
										<li>
											<h5 class="leaf">4.3.1.4&nbsp;使用建议</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">4.3.2&nbsp;委托</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">4.3.2.1&nbsp;委托（链）</h5>
										</li>
										<li>
											<h5 class="leaf">4.3.2.2&nbsp;系统委托</h5>
										</li>
										<li>
											<h5 class="leaf">4.3.2.3&nbsp;匿名方法</h5>
										</li>
										<li>
											<h5 class="leaf">4.3.2.4&nbsp;调用方式</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">4.3.3&nbsp;通知</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">4.3.3.1&nbsp;委托回调</h5>
										</li>
										<li>
											<h5 class="leaf">4.3.3.2&nbsp;事件</h5>
										</li>
									</ol>
								</li>
							</ol>
						</li>
						<li>
							<h3 class="branch">4.4&nbsp;泛型集合</h3>
							<input type="checkbox" />
							<ol>
								<li>
									<h4 class="branch">4.4.1&nbsp;集合类</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">4.4.1.1&nbsp;IEnumerable</h5>
										</li>
										<li>
											<h5 class="leaf">4.4.1.2&nbsp;IEnumerator</h5>
										</li>
										<li>
											<h5 class="leaf">4.4.1.3&nbsp;ICollection</h5>
										</li>
										<li>
											<h5 class="leaf">4.4.1.4&nbsp;IDictionary</h5>
										</li>
										<li>
											<h5 class="leaf">4.4.1.5&nbsp;ILookup</h5>
										</li>
										<li>
											<h5 class="leaf">4.4.1.6&nbsp;IList</h5>
										</li>
										<li>
											<h5 class="leaf">4.4.1.7&nbsp;ISet</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">4.4.2&nbsp;集合操作</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">4.4.2.1&nbsp;线程安全</h5>
										</li>
										<li>
											<h5 class="leaf">4.4.2.2&nbsp;索引符</h5>
										</li>
										<li>
											<h5 class="leaf">4.4.2.3&nbsp;比较</h5>
										</li>
										<li>
											<h5 class="leaf">4.4.2.4&nbsp;排序</h5>
										</li>
										<li>
											<h5 class="leaf">4.4.2.5&nbsp;交并补差</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="leaf">4.4.3&nbsp;泛型</h4>
								</li>
							</ol>
						</li>
						<li>
							<h3 class="branch">4.5&nbsp;面向对象</h3>
							<input type="checkbox" />
							<ol>
								<li>
									<h4 class="leaf">4.5.1&nbsp;封装</h4>
								</li>
								<li>
									<h4 class="branch">4.5.2&nbsp;继承</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">4.5.2.1&nbsp;抽象类</h5>
										</li>
										<li>
											<h5 class="leaf">4.5.2.2&nbsp;接口</h5>
											<p>接口的隐式和显式实现。</p>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="leaf">4.5.3&nbsp;多态</h4>
								</li>
								<li>
									<h4 class="branch">4.5.4&nbsp;类</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">4.5.4.1&nbsp;类的修饰符</h5>
										</li>
										<li>
											<h5 class="leaf">4.5.4.2&nbsp;成员的修饰符</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">4.5.5&nbsp;对象</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">4.5.5.1&nbsp;构造函数</h5>
										</li>
										<li>
											<h5 class="leaf">4.5.5.2&nbsp;析构函数</h5>
										</li>
										<li>
											<h5 class="leaf">4.5.5.3&nbsp;对象的拷贝</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="leaf">4.5.6&nbsp;协变和逆变</h4>
								</li>
							</ol>

						</li>
						<li>
							<h3 class="branch">4.6&nbsp;异常处理</h3>
							<p>任何应用中，都应该充分考虑对异常的处理，之前在海豚的时候，有位同学没有处理好异步线程的异常直接导致程序崩溃，说多了都是泪ε=(´ο｀*)))唉。</p>
							<input type="checkbox" />
							<ol>
								<li>
									<h4 class="leaf">4.6.1&nbsp;异常的抛出</h4>
								</li>
								<li>
									<h4 class="leaf">4.6.2&nbsp;异常的捕获与处理</h4>
								</li>
							</ol>
						</li>
						<li>
							<h3 class="branch">4.7&nbsp;线程模型</h3>
							<input type="checkbox" />
							<ol>
								<li>
									<h4 class="branch">4.7.1&nbsp;线程的类别</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">4.7.1.1&nbsp;Windows线程</h5>
										</li>
										<li>
											<h5 class="leaf">4.7.1.2&nbsp;托管线程</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">4.7.2&nbsp;线程的模式</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">4.7.2.1&nbsp;用户模式</h5>
										</li>
										<li>
											<h5 class="leaf">4.7.2.2&nbsp;内核模式</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">4.7.3&nbsp;线程的结构</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">4.7.3.1&nbsp;线程环境块</h5>
										</li>
										<li>
											<h5 class="leaf">4.7.3.2&nbsp;用户模式栈</h5>
										</li>
										<li>
											<h5 class="leaf">4.7.3.3&nbsp;内核模式栈</h5>
										</li>
										<li>
											<h5 class="leaf">4.7.3.4&nbsp;线程内核对象</h5>
											<p>线程上线文包括：调用上线下文、同步上下文等，要考虑上下文的流动和切换。</p>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">4.7.4&nbsp;线程的本地化存储</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">4.7.4.1&nbsp;ThreadStatic</h5>
										</li>
										<li>
											<h5 class="leaf">4.7.4.2&nbsp;NamedDataSlot</h5>
										</li>
										<li>
											<h5 class="leaf">4.7.4.3&nbsp;UnNamedDataSlot</h5>
										</li>
										<li>
											<h5 class="leaf">4.7.4.4&nbsp;ThreadLocal</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">4.7.5&nbsp;线程的同步机制</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">4.7.5.1&nbsp;非阻塞同步（用户模式）</h5>
										</li>
										<li>
											<h5 class="leaf">4.7.5.2&nbsp;阻塞同步（混合模式）</h5>
										</li>
										<li>
											<h5 class="leaf">4.7.5.3&nbsp;同步事件和等待句柄（内核模式）</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">4.7.6&nbsp;线程模型</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">4.7.6.1&nbsp;并行（TPL）</h5>
										</li>
										<li>
											<h5 class="leaf">4.7.6.2&nbsp;异步（TPL）</h5>
										</li>
										<li>
											<h5 class="leaf">4.7.6.3&nbsp;线程池</h5>
										</li>
										<li>
											<h5 class="leaf">4.7.6.4&nbsp;Thread</h5>
										</li>
									</ol>
								</li>
							</ol>
						</li>
						<li>
							<h3 class="branch">4.8&nbsp;.Net&nbsp;Framework</h3>
							<input type="checkbox" />
							<ol>
								<li>
									<h4 class="leaf">4.8.1&nbsp;CLR</h4>
								</li>
								<li>
									<h4 class="leaf">4.8.2&nbsp;IL</h4>
								</li>
								<li>
									<h4 class="leaf">4.8.3&nbsp;CTS</h4>
								</li>
								<li>
									<h4 class="leaf">4.8.4&nbsp;CLS</h4>
								</li>
							</ol>
						</li>
						<li>
							<h3 class="branch">4.9&nbsp;程序集</h3>
							<input type="checkbox" />
							<ol>
								<li>
									<h4 class="branch">4.9.1&nbsp;组成元素</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">4.9.1.1&nbsp;清单</h5>
										</li>
										<li>
											<h5 class="leaf">4.9.1.2&nbsp;托管模块</h5>
										</li>
										<li>
											<h5 class="leaf">4.9.1.3&nbsp;资源</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="leaf">4.9.2&nbsp;版本部署策略</h4>
								</li>
								<li>
									<h4 class="leaf">4.9.3&nbsp;GAC</h4>
								</li>
								<li>
									<h4 class="leaf">4.9.4&nbsp;Related Types</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">4.9.4.1&nbsp;Assembly</h5>
										</li>
										<li>
											<h5 class="leaf">4.9.4.2&nbsp;Module</h5>
										</li>
										<li>
											<h5 class="leaf">4.9.4.3&nbsp;Type</h5>
										</li>
										<li>
											<h5 class="leaf">4.9.4.4&nbsp;*Info</h5>
										</li>
										<li>
											<h5 class="leaf">4.9.4.5&nbsp;Activator</h5>
										</li>
										<li>
											<h5 class="leaf">4.9.4.6&nbsp;Attribute</h5>
										</li>
									</ol>
								</li>
							</ol>
						</li>
						<li>
							<h3 class="branch">4.10&nbsp;程序域</h3>
							<input type="checkbox" />
							<ol>
								<li>
									<h4 class="branch">4.10.1&nbsp;封送</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">4.10.1.1&nbsp;按值封送</h5>
										</li>
										<li>
											<h5 class="leaf">4.10.1.2&nbsp;按引用封送</h5>
										</li>
									</ol>
								</li>
								</li>
								<li>
									<h4 class="branch">4.10.2&nbsp;分类</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">4.10.2.1&nbsp;系统域</h5>
										</li>
										<li>
											<h5 class="leaf">4.10.2.2&nbsp;共享域</h5>
										</li>
										<li>
											<h5 class="leaf">4.10.2.3&nbsp;默认域</h5>
										</li>
									</ol>
								</li>
							</ol>
						</li>
						<li>
							<h3 class="branch">4.11&nbsp;存储分配</h3>
							<input type="checkbox" />
							<ol>
								<li>
									<h4 class="leaf">4.11.1&nbsp;流和持久化存储</h4>
								</li>
								<li>
									<h4 class="leaf">4.11.2&nbsp;常量存储</h4>
								</li>
								<li>
									<h4 class="leaf">4.11.3&nbsp;寄存器存储</h4>
								</li>
								<li>
									<h4 class="branch">4.11.4&nbsp;虚拟内存</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">4.11.4.1&nbsp;栈</h5>
										</li>
										<li>
											<h5 class="branch">4.11.4.2&nbsp;堆</h5>
											<input type="checkbox" />
											<ol>
												<li>
													<h6 class="leaf">4.11.4.2.1&nbsp;按需加载类型</h6>
												</li>
												<li>
													<h6 class="leaf">4.11.4.2.2&nbsp;即时编译</h6>
												</li>
												<li>
													<h6 class="leaf">4.11.4.2.3&nbsp;LOH</h6>
												</li>
												<li>
													<h6 class="leaf">4.11.4.2.4&nbsp;SOH</h6>
												</li>
												<li>
													<h6 class="leaf">4.11.4.2.5&nbsp;GCRoot</h6>
												</li>
												<li>
													<h6 class="leaf">4.11.4.2.6&nbsp;托管资源的清理</h6>
												</li>
												<li>
													<h6 class="leaf">4.11.4.2.7&nbsp;非托管资源的清理</h6>
												</li>
											</ol>
											<p>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="leaf">4.11.5&nbsp;内存泄漏</h4>
									<p>即时有垃圾回收器来维护托管对象，并不意味着不会出现内存泄漏，之前某个站点的内存从1G以内迅速飙升到8G，抓取dump的时候还废了好大劲。</p>
								</li>
							</ol>
						</li>
						<li>
							<h3 class="branch">4.12&nbsp;反射及优化</h3>
							<input type="checkbox" />
							<ol>
								<li>
									<h4 class="leaf">4.12.1&nbsp;动态编译</h4>
									<p>利用动态程序集的动态加载，实现运行时动态的增加功能或修复bug，相关分享：<a href="http://www.cnblogs.com/LoveOfPrince/p/6336472.html" target="_blank">计算密集型分布式内存存储和运算平台架构</a></p>
								</li>
								<li>
									<h4 class="branch">4.12.2&nbsp;优化策略</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">4.12.2.1&nbsp;Emit</h5>
										</li>
										<li>
											<h5 class="leaf">4.12.2.2&nbsp;Expression Tree</h5>
										</li>
										<li>
											<h5 class="leaf">4.12.2.3&nbsp;Delegat</h5>
										</li>
										<li>
											<h5 class="leaf">4.12.2.4&nbsp;CodeDom</h5>
										</li>
									</ol>
								</li>
							</ol>
						</li>
					</ol>
				</li>
				<li>
					<h2 class="branch">5.&nbsp;数据结构和算法</h2>
					<p>这块知识，目前的大多工作场景中直接使用的很少，最多偶尔借鉴一些思想，导致有印象、有想法但不精通，关键还记忆跟不上了，有点配不上从小学一直以来的数学成绩了。</p>
					<p>本质上，这块东西是在大学里做ACM竞赛相关的创新项目时整理的，后来慢慢的补充和完善，偶尔翻翻也不错，开阔一下思路，或许以后有机器学习或深度学习工作方向的平台，也是不错的基础。</p>
					<input type="checkbox" checked="checked" />
					<ol>
						<li>
							<h3 class="branch">5.1&nbsp;数论</h3>
							<input type="checkbox" />
							<ol>
								<li>
									<h4 class="leaf">5.1.1&nbsp;求整</h4>
								</li>
								<li>
									<h4 class="branch">5.1.2&nbsp;整除</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">5.1.2.1&nbsp;整数的质因数分解</h5>
										</li>
										<li>
											<h5 class="leaf">5.1.2.2&nbsp;1024!末尾有多少个0</h5>
										</li>
										<li>
											<h5 class="leaf">5.1.2.3&nbsp;编程实现两个正整数的除法</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="leaf">5.1.3&nbsp;带余数除法</h4>
								</li>
								<li>
									<h4 class="branch">5.1.4&nbsp;同余</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">5.1.4.1&nbsp;中国剩余定理</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">5.1.5&nbsp;最大公约数和最小公倍数</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">5.1.5.1&nbsp;辗转相除法</h5>
										</li>
										<li>
											<h5 class="leaf">5.1.5.2&nbsp;连续整数检测法</h5>
										</li>
										<li>
											<h5 class="leaf">5.1.5.3&nbsp;欧几里得游戏</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">5.1.6&nbsp;素数</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">5.1.6.1&nbsp;定义法</h5>
										</li>
										<li>
											<h5 class="leaf">5.1.6.2&nbsp;素数产生器</h5>
										</li>
										<li>
											<h5 class="leaf">5.1.6.3&nbsp;随机算法</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">5.1.7&nbsp;进制</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">5.1.7.1&nbsp;求十进制数对应的二进制长度</h5>
										</li>
										<li>
											<h5 class="leaf">5.1.7.2&nbsp;求十进制数对应二进制从低到高的第i位的数值</h5>
										</li>
										<li>
											<h5 class="leaf">5.1.7.3&nbsp;整数的二进制表示中的1的个数</h5>
										</li>
										<li>
											<h5 class="leaf">5.1.7.4&nbsp;判断整数是否为2的次幂</h5>
										</li>
										<li>
											<h5 class="leaf">5.1.7.5&nbsp;求a的b次幂对n的求模</h5>
										</li>
										<li>
											<h5 class="leaf">5.1.7.6&nbsp;任意进制的转化</h5>
										</li>
										<li>
											<h5 class="leaf">5.1.7.7&nbsp;求1+2+...n</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">5.1.8&nbsp;排列</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">5.1.8.1&nbsp;整数的排列数</h5>
										</li>
										<li>
											<h5 class="leaf">5.1.8.2&nbsp;序列元素的全排列</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">5.1.9&nbsp;组合</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">5.1.9.1&nbsp;整数的组合数</h5>
										</li>
										<li>
											<h5 class="leaf">5.1.9.2&nbsp;序列元素的全组合</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">5.1.10&nbsp;数列</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">5.1.10.1&nbsp;判断n是否是某个数的平方</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">5.1.11&nbsp;高精度运算</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">5.1.11.1&nbsp;大数乘小数</h5>
										</li>
										<li>
											<h5 class="leaf">5.1.11.2&nbsp;大数阶乘</h5>
										</li>
										<li>
											<h5 class="leaf">5.1.11.3&nbsp;求r的n次幂</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="leaf">5.1.12&nbsp;密码学</h4>
								</li>
							</ol>
						</li>
						<li>
							<h3 class="branch">5.2&nbsp;计算几何</h3>
							<input type="checkbox" />
							<ol>
								<li>
									<h4 class="branch">5.2.1&nbsp;矢量</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">5.2.1.1&nbsp;计算两向量间的角度</h5>
										</li>
										<li>
											<h5 class="leaf">5.2.1.2&nbsp;最大斜率</h5>
										</li>
										<li>
											<h5 class="leaf">5.2.1.3&nbsp;计算行列式的值</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">5.2.2&nbsp;矩阵</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">5.2.2.1&nbsp;稀疏矩阵</h5>
										</li>
										<li>
											<h5 class="leaf">5.2.2.2&nbsp;将多维数组转化为一维数组</h5>
										</li>
										<li>
											<h5 class="leaf">5.2.2.3&nbsp;求一个矩阵中的最大的二维矩阵（元素和最大）</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">5.2.3&nbsp;幻方</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">5.2.3.1&nbsp;幻方判断</h5>
										</li>
										<li>
											<h5 class="leaf">5.2.3.2&nbsp;Merzirac法构造奇数阶幻方</h5>
										</li>
										<li>
											<h5 class="leaf">5.2.3.3&nbsp;Horse法构造奇数阶幻方</h5>
										</li>
										<li>
											<h5 class="leaf">5.2.3.4&nbsp;Strachey法构造单偶幻方</h5>
										</li>
										<li>
											<h5 class="leaf">5.2.3.5&nbsp;Spring法构造双偶幻方</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">5.2.4&nbsp;点、线段、直线</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">5.2.4.1&nbsp;两线段相交判断</h5>
										</li>
										<li>
											<h5 class="leaf">5.2.4.2&nbsp;线段与直线相交判断</h5>
										</li>
										<li>
											<h5 class="leaf">5.2.4.3&nbsp;点在线段上判断</h5>
										</li>
										<li>
											<h5 class="leaf">5.2.4.4&nbsp;两直线相交</h5>
										</li>
										<li>
											<h5 class="leaf">5.2.4.5&nbsp;对称</h5>
										</li>
										<li>
											<h5 class="leaf">5.2.4.6&nbsp;平移旋转</h5>
										</li>
										<li>
											<h5 class="leaf">5.2.4.7&nbsp;点到直线的最短距离</h5>
										</li>
										<li>
											<h5 class="leaf">5.2.4.8&nbsp;点到线段的最短距离</h5>
										</li>
										<li>
											<h5 class="leaf">5.2.4.9&nbsp;查找二维极大点集</h5>
										</li>
										<li>
											<h5 class="leaf">5.2.4.10&nbsp;查找二维最近点对</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">5.2.5&nbsp;多边形</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">5.2.5.1&nbsp;海伦公式求三角形面积</h5>
										</li>
										<li>
											<h5 class="leaf">5.2.5.2&nbsp;梯形面积作差法求任意凸凹多边形的面积</h5>
										</li>
										<li>
											<h5 class="leaf">5.2.5.3&nbsp;叉乘法求任意凸凹多边形的面积</h5>
										</li>
										<li>
											<h5 class="leaf">5.2.5.4&nbsp;三角形外接圆</h5>
										</li>
										<li>
											<h5 class="leaf">5.2.5.5&nbsp;三角形内切圆</h5>
										</li>
										<li>
											<h5 class="leaf">5.2.5.6&nbsp;正方形和圆相交的判断</h5>
										</li>
										<li>
											<h5 class="leaf">5.2.5.7&nbsp;人过赤道</h5>
										</li>
										<li>
											<h5 class="leaf">5.2.5.8&nbsp;判断点造多边形内部</h5>
											<p>面积分割法、拐向法、射线法。</p>
										</li>
										<li>
											<h5 class="leaf">5.2.5.9&nbsp;凸包的判定和创建</h5>
										</li>
									</ol>
								</li>
							</ol>
						</li>
						<li>
							<h3 class="branch">5.3&nbsp;线性结构</h3>
							<input type="checkbox" />
							<ol>
								<li>
									<p>相关分享：</p>
									<p><a href="http://www.cnblogs.com/LoveOfPrince/p/5701588.html" target="_blank">偏移二分查找</a></p>
								</li>
								<li>
									<h4 class="branch">5.3.1&nbsp;顺序表</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">5.3.1.1&nbsp;顺序查找</h5>
										</li>
										<li>
											<h5 class="leaf">5.3.1.2&nbsp;通用二分查找</h5>
										</li>
										<li>
											<h5 class="leaf">5.3.1.3&nbsp;偏移二分查找</h5>
											<p>相关分享：<a href="http://www.cnblogs.com/LoveOfPrince/p/5701588.html" target="_blank">偏移二分查找</a></p>
										</li>
										<li>
											<h5 class="leaf">5.3.1.4&nbsp;有序数组中查找指定元素出现的次数</h5>
										</li>
										<li>
											<h5 class="leaf">5.3.1.5&nbsp;有序数组中查找求和等于指定值的两个元素</h5>
										</li>
										<li>
											<h5 class="leaf">5.3.1.6&nbsp;调整数组顺序使奇书位于偶数前面</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">5.3.2&nbsp;链表</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">5.3.2.1&nbsp;合并有序链表</h5>
										</li>
										<li>
											<h5 class="leaf">5.3.2.2&nbsp;单链表逆序</h5>
										</li>
										<li>
											<h5 class="leaf">5.3.2.3&nbsp;从尾到头输出链表</h5>
										</li>
										<li>
											<h5 class="leaf">5.3.2.4&nbsp;约瑟夫问题</h5>
										</li>
										<li>
											<h5 class="leaf">5.3.2.5&nbsp;判断两个单链表是否相交</h5>
										</li>
										<li>
											<h5 class="leaf">5.3.2.6&nbsp;在O(1)时间内删除链表结点</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">5.3.3&nbsp;栈</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">5.3.3.1&nbsp;栈的push、pop序列</h5>
										</li>
										<li>
											<h5 class="leaf">5.3.3.2&nbsp;设计一个min、push、pop时间复杂度都是O(1)的栈</h5>
											<p>很早之前，一个要好的同学参加笔试，有过一个类似的题目，我还用JAVA快速实现了下，可惜记不清楚具体内容了，只记得是几篇全英文的题目。</p>
										</li>
										<li>
											<h5 class="leaf">5.3.3.3&nbsp;用栈实现队列</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="leaf">5.3.4&nbsp;队列</h4>
								</li>
								<li>
									<h4 class="branch">5.3.5&nbsp;字符串</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">5.3.5.1&nbsp;BF算法</h5>
										</li>
										<li>
											<h5 class="leaf">5.3.5.2&nbsp;KMP模式串匹配</h5>
										</li>
										<li>
											<h5 class="leaf">5.3.5.3&nbsp;模式串匹配的随机算法</h5>
										</li>
										<li>
											<h5 class="leaf">5.3.5.4&nbsp;翻转句子中的单词顺序</h5>
										</li>
										<li>
											<h5 class="leaf">5.3.5.5&nbsp;左旋转字符串</h5>
										</li>
										<li>
											<h5 class="leaf">5.3.5.6&nbsp;在字符串中查找连续最长的数字串</h5>
										</li>
										<li>
											<h5 class="leaf">5.3.5.7&nbsp;最短子串</h5>
										</li>
										<li>
											<h5 class="leaf">5.3.5.8&nbsp;词语搭配</h5>
										</li>
									</ol>
								</li>
							</ol>
						</li>
						<li>
							<h3 class="branch">5.4&nbsp;树</h3>
							<input type="checkbox" />
							<ol>
								<li>
									<h4 class="branch">5.4.1&nbsp;树的结构</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">5.4.1.1&nbsp;二叉树</h5>
										</li>
										<li>
											<h5 class="leaf">5.4.1.2&nbsp;满二叉树</h5>
										</li>
										<li>
											<h5 class="leaf">5.4.1.3&nbsp;完全二叉树</h5>
										</li>
										<li>
											<h5 class="leaf">5.4.1.4&nbsp;二叉排序树</h5>
										</li>
										<li>
											<h5 class="leaf">5.4.1.5&nbsp;红黑树</h5>
										</li>
										<li>
											<h5 class="leaf">5.4.1.6&nbsp;二叉平衡树</h5>
										</li>
										<li>
											<h5 class="leaf">5.4.1.7&nbsp;B-树</h5>
										</li>
										<li>
											<h5 class="leaf">5.4.1.8&nbsp;霍夫曼树</h5>
										</li>
									</ol>
								</li>
								<li>
									<h4 class="branch">5.4.2&nbsp;树搜索算法</h4>
									<input type="checkbox" />
									<ol>
										<li>
											<h5 class="leaf">5.4.2.1&nbsp;枚举法</h5>
										</li>
										<li>
											<h5 class="leaf">5.4.2.2&nbsp;先序遍历&nbsp;深度优先搜索</h5>
										</li>
										<li>
											<h5 class="leaf">5.4.2.3&nbsp;回溯法</h5>
										</li>
										<li>
											<h5 class="leaf">5.4.2.4&nbsp;层次遍历&nbsp;广度优先搜索</h5>
										</li>
										<li>
											<h5 class="leaf">5.4.2.5&nbsp;双向广度优先搜索</h5>
										</li>
										<li>
											<h5 class="leaf">5.4.2.6&nbsp;中序遍历</h5>
										</li>
										<li>
											<h5 class="leaf">5.4.2.7&nbsp;后序遍历</h5>
										</li>
										<li>
											<h5 class="leaf">5.4.2.8&nbsp;最佳优先搜索策略</h5>
										</li>
										<li>
											<h5 class="leaf">5.4.2.9&nbsp;剪纸搜搜算法</h5>
										</li>
										<li>
											<h5 class="leaf">5.4.2.10&nbsp;分支限界策略</h5>
										</li>
										<li>
											<h5 class="leaf">5.4.2.11&nbsp;A*算法</h5>
										</li>
										<li>
											<h5 class="leaf">5.4.2.12&nbsp;堆查找算法</h5>
										</li>
									</ol>
								</li>
							</ol>
						</li>
						<li>
							<h3 class="branch">5.4&nbsp;图</h3>
							<input type="checkbox" />
							<ol>
								<li>
									<h4 class="leaf">5.4.1&nbsp;有向无环图的拓补排序</h4>
								</li>
								<li>
									<h4 class="leaf">5.4.2&nbsp;有向无环图的最长路径</h4>
								</li>
								<li>
									<h4 class="leaf">5.4.3&nbsp;无向图的极大联通子图</h4>
								</li>
								<li>
									<h4 class="leaf">5.4.4&nbsp;二连通图</h4>
								</li>
								<li>
									<h4 class="leaf">5.4.5&nbsp;无向连通图的割点</h4>
								</li>
								<li>
									<h4 class="leaf">5.4.5&nbsp;无向连通图的优先生成树</h4>
								</li>
								<li>
									<h4 class="leaf">5.4.6&nbsp;欧拉回路</h4>
								</li>
								<li>
									<h4 class="leaf">5.4.7&nbsp;最短路径</h4>
								</li>
								<li>
									<h4 class="leaf">5.4.8&nbsp;最大网络流</h4>
								</li>
								<li>
									<h4 class="leaf">5.4.9&nbsp;带权图的最小生成树</h4>
									<p>克鲁斯科尔算法，普利姆算法。</p>
								</li>
								<li>
									<h4 class="leaf">5.4.10&nbsp;Voronoi图</h4>
								</li>
								<li>
									<h4 class="leaf">5.4.11&nbsp;图的顶点覆盖的近似算法</h4>
								</li>
								<li>
									<h4 class="leaf">5.4.12&nbsp;欧几里得旅行商的近似算法</h4>
								</li>
								<li>
									<h4 class="leaf">5.4.13&nbsp;图中从某个顶点开始的哈密尔顿回路的近似算法</h4>
								</li>
							</ol>
						</li>
						<li>
							<h3 class="branch">5.5&nbsp;动态规划</h3>
							<p>动态规划是运筹学的重要分支，用于解决多阶段决策过程最优化问题，采用分治策略，通过归纳、递归、递推的方法先求解子问题决策序列的最优解，再用分支限界策略减少计算量以避免穷尽全部解空间，从而系统化地逐步解决问题并获得最优解。</p>
							<input type="checkbox" />
							<ol>
								<li>
									<h4 class="leaf">5.5.1&nbsp;Fibonacci数列</h4>
								</li>
								<li>
									<h4 class="leaf">5.5.2&nbsp;N级台阶跳法</h4>
								</li>
								<li>
									<h4 class="leaf">5.5.3&nbsp;天平查找较轻的球</h4>
								</li>
								<li>
									<h4 class="leaf">5.5.4&nbsp;天平查找质量异常的球</h4>
								</li>
								<li>
									<h4 class="leaf">5.5.5&nbsp;从1到N的正整数中1出现的次数</h4>
								</li>
								<li>
									<h4 class="leaf">5.5.5&nbsp;1的数目的延伸</h4>
								</li>
								<li>
									<h4 class="leaf">5.5.6&nbsp;最小正整数</h4>
								</li>
								<li>
									<h4 class="leaf">5.5.7&nbsp;看不见的门</h4>
								</li>
								<li>
									<h4 class="leaf">5.5.8&nbsp;子序列的最大和</h4>
								</li>
								<li>
									<h4 class="leaf">5.5.9&nbsp;序列中两元素差的绝对值最小的值</h4>
								</li>
								<li>
									<h4 class="leaf">5.5.10&nbsp;和为N的连续正整数序列</h4>
								</li>
								<li>
									<h4 class="leaf">5.5.11&nbsp;连续相邻判断</h4>
								</li>
								<li>
									<h4 class="leaf">5.5.12&nbsp;二序列比对问题</h4>
								</li>
								<li>
									<h4 class="leaf">5.5.13&nbsp;两等长序列元素和相差最小</h4>
								</li>
								<li>
									<h4 class="leaf">5.5.14&nbsp;序列相似性</h4>
								</li>
								<li>
									<h4 class="leaf">5.5.15&nbsp;最长公共子序列</h4>
								</li>
								<li>
									<h4 class="leaf">5.5.16&nbsp;最长递减子序列</h4>
								</li>
								<li>
									<h4 class="leaf">5.5.17&nbsp;从1到N的序列中查找求和等于M的任意组合</h4>
								</li>
								<li>
									<h4 class="leaf">5.5.18&nbsp;序列M等分</h4>
								</li>
								<li>
									<h4 class="leaf">5.5.19&nbsp;最小背包数量</h4>
								</li>
								<li>
									<h4 class="leaf">5.5.20&nbsp;现代谜题</h4>
								</li>
								<li>
									<h4 class="leaf">5.5.21&nbsp;发放金条问题</h4>
								</li>
								<li>
									<h4 class="leaf">5.5.22&nbsp;根据上排列的十个数，填写下排列的十个数</h4>
								</li>
								<li>
									<h4 class="leaf">5.5.23&nbsp;N对括号有多少种匹配方式</h4>
								</li>
								<li>
									<h4 class="leaf">5.5.24&nbsp;Tromino谜题</h4>
								</li>
								<li>
									<h4 class="leaf">5.5.25&nbsp;蚂蚁爬树</h4>
								</li>
								<li>
									<h4 class="leaf">5.5.26&nbsp;灯和开关的控制问题</h4>
								</li>
								<li>
									<h4 class="leaf">5.5.27&nbsp;4张红色的牌和4张蓝色的牌</h4>
								</li>
							</ol>
						</li>
						<li>
							<h3 class="branch">5.6&nbsp;排序</h3>
							<P>将一组能根据关键字比较大小的元素有序的过程，称为排序。不同的排序算法，有各自的时空复杂度和适用场景。</p>
							<input type="checkbox" />
							<ol>
								<li>
									<h4 class="leaf">5.6.1&nbsp;直接插入排序</h4>
								</li>
								<li>
									<h4 class="leaf">5.6.2&nbsp;折半插入排序</h4>
								</li>
								<li>
									<h4 class="leaf">5.6.3&nbsp;二路插入排序</h4>
								</li>
								<li>
									<h4 class="leaf">5.6.4&nbsp;希尔排序</h4>
								</li>
								<li>
									<h4 class="leaf">5.6.5&nbsp;梳排序</h4>
								</li>
								<li>
									<h4 class="leaf">5.6.5&nbsp;图书馆排序</h4>
								</li>
								<li>
									<h4 class="leaf">5.6.6&nbsp;冒泡排序</h4>
								</li>
								<li>
									<h4 class="leaf">5.6.7&nbsp;鸡尾酒排序</h4>
								</li>
								<li>
									<h4 class="leaf">5.6.8&nbsp;地精排序</h4>
								</li>
								<li>
									<h4 class="leaf">5.6.9&nbsp;珠排序</h4>
								</li>
								<li>
									<h4 class="leaf">5.6.10&nbsp;奇偶排序</h4>
								</li>
								<li>
									<h4 class="leaf">5.6.11&nbsp;快速排序</h4>
								</li>
								<li>
									<h4 class="leaf">5.6.12&nbsp;简单选择排序</h4>
								</li>
								<li>
									<h4 class="leaf">5.6.13&nbsp;树形选择排序</h4>
								</li>
								<li>
									<h4 class="leaf">5.6.14&nbsp;堆排序</h4>
								</li>
								<li>
									<h4 class="leaf">5.6.15&nbsp;归并排序</h4>
								</li>
								<li>
									<h4 class="leaf">5.6.16&nbsp;Strand排序</h4>
								</li>
								<li>
									<h4 class="leaf">5.6.17&nbsp;桶排序</h4>
								</li>
								<li>
									<h4 class="leaf">5.6.18&nbsp;基数排序</h4>
								</li>
								<li>
									<h4 class="leaf">5.6.19&nbsp;鸽巢排序</h4>
								</li>
								<li>
									<h4 class="leaf">5.6.20&nbsp;计数排序</h4>
								</li>
								<li>
									<h4 class="leaf">5.6.21&nbsp;Cycle排序</h4>
								</li>
								<li>
									<h4 class="leaf">5.6.22&nbsp;Proxmap排序</h4>
								</li>
								<li>
									<h4 class="leaf">5.6.23&nbsp;Flash排序</h4>
								</li>
							</ol>
						</li>
					</ol>
				</li>
			</ol>
		</div>
		
	</body>

</html>