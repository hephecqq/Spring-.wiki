AspectJ
<p>@AspectJ的风格类似与纯Java注解的普通java类
Spring可以使用AspectJ来做切入点解析
AOP的运行时仍旧是纯的Spring AOP，对AspectJ的编译器或者枳入无依赖性</p>
<p>
Spring中配置@AspectJ
对@AspectJ支持可以使用XML或者Java风格的配置
确保AspectJ的aspectjweaver.jar库包含在应用程序中的classpath中
@Configuration
@EnableAspectJAutoProxy
public class AppConfig{
  
}
</p>
<p>xml配置文件的方式
 <aop:aspectj-autoproxy>
</p>
<p>
aspect
@AspectJ切面使用@Aspect注解配置,拥有@AspectJ的任何bean将被Spring自动识别并应用
用@AspectJ注解的类可以有方法和字段，他们也可能包含切入点(pointcut)
通知（Advice）和引入(introduction)声明。
</p>
