# 分布式系统面临的问题
## 本文主要针对断路器模式，记录其一些测试结果。
> 当多个微服务之间存在调用关系（A调用B和E，B调用C和F，C调用D和G此为“扇出”），如果在扇出链路上某个微服务响应时间长或者长时间未响应，将会导致某个微服务占用越来越多的资源，最后导致整个系统崩溃，即：“雪崩效应”。~~（雪崩的时候，没有哪片雪花是无辜的）~~

### 为了防止“雪崩效应”（也称为级联效应，级联故障），常见容错方案：
* 超时  即：给定每个连接的时间，时间到了自动返回一个兜底结果 ~~(只要我跑的足够快，我就不会被猪队友拖死）~~
* 限流  即：限制微服务最大的调用数量（设置最大的QBS）~~（没有金刚钻别揽瓷器活）~~
* 仓壁模式  即：每个微服务都有自己独立的线程池，每个微服务之间不能调用别人的线程池（线程池有自己的拒绝策略，如果此微服务挂了，还有其他的微服务调用时直接拒绝）
* 断路器模式  即：监控+开关，在一定时间内错误率或者错误次数达到一定的阈值，那么我们就认为此微服务挂了。断路器打开，其他的服务调用直接拒绝。等过一段时间后，微服务自己去尝试服务调用，如果此次调用成功，断路器关闭。微服务恢复到正常状态。否则断路器继续开启（还是认为此微服务挂了）。

关于断路器模式，其他详情可查看马丁福勒论文：https://martinfowler.com/bliki/CircuitBreaker.html

## 本项目中的关于Hystrix基础测试为hystrix-payment8001，hystrix-order80
### 服务提供端8001provider
```
    @GetMapping("/payment/hystrix/ok/{id}")
    public String paymentInfo_OK(@PathVariable("id") Integer id){
        String result = paymentService.paymentInfo_OK(id);
        log.info("*******result:"+result);
        return result;
    }
    @GetMapping("/payment/hystrix/timeout/{id}")
    public String paymentInfo_TimeOut(@PathVariable("id") Integer id){
        String result = paymentService.payment_Timeout(id);
        log.info("*******result:"+result);
        return result;
    }
```
### 服务调用端80consumer
```
@RestController
@Slf4j
@DefaultProperties(defaultFallback = "payment_Global_FallbackMethod")
public class OrderHystrixController {
    @Resource
    private PaymentHystrixService paymentHystrixService;    // Feign接口 远程调用

    @GetMapping("/consumer/payment/hystrix/ok/{id}")
    public String paymentInfo_OK(@PathVariable("id") Integer id){
        String result = paymentHystrixService.paymentInfo_OK(id);
        log.info("*******result:"+result);
        return result;
    }

    //超时降级演示
//    @HystrixCommand(fallbackMethod = "payment_TimeoutHandler",commandProperties = {
//            @HystrixProperty(name="execution.isolation.thread.timeoutInMilliseconds",value="15000")//超过1.5秒就降级自己
//    })
    @HystrixCommand
    @GetMapping("/consumer/payment/hystrix/timeout/{id}")
    public String paymentInfo_TimeOut(@PathVariable("id") Integer id){
        //int age= 1/0;
        String result = paymentHystrixService.paymentInfo_TimeOut(id);
        log.info("*******result:"+result);
        return result;
    }

    //降级方法 声明 与 业务方法 保持一致 （参数和返回结果必须保持一致）
    //兜底方法，上面方法出问题,我来处理，返回一个出错信息
//    public String payment_TimeoutHandler(Integer id) {
//        return "我是消费者80,对方支付系统繁忙请10秒后再试。或自己运行出错，请检查自己。";
//    }
//
////    //下面是全局fallback方法
//    public String payment_Global_FallbackMethod(){
//        return "Global异常处理信息，请稍后再试,(┬＿┬)";
//    }

```
#### 其中独有的降级方法为：payment_TimeoutHandler
#### 其中全局fallback方法为：payment_Global_FallbackMethod
### 将服务调用端降级方法提取成独立降级类为：
```
// 降级处理类
@Service
public class PaymentFallbackService implements PaymentHystrixService{
    @Override
    public String paymentInfo_OK(Integer id) {
        return "-----PaymentFallbackService fall back-paymentInfo_OK , (┬＿┬)";
    }

    @Override
    public String paymentInfo_TimeOut(Integer id) {
        return "-----PaymentFallbackService fall back-paymentInfo_TimeOut , (┬＿┬)";
    }
}
```
#### 如果需要使用OpenFeign，请启动7001端口子项目
#### 如果想要使用HystrixDashboard服务监控，请启动9001端口子项目

## 远程调用测试结果总结：
1. 如果80自身异常，如果存在特有降级方法与全局降级方法，走特有降级方法
2. 如果80自身异常，不存在特有降级方法与全局降级方法，有降级类。不走降级类。直接走远程调用的降级方法（即：走服务提供端相对应降级方法，如果服务提供端没有，着走默认页面）
3. 降级方法处理类（即：降级类），只能处理远程调用中出现的超时，异常问题。consumer80中出现的超时，异常 降级方法处理类无法处理（即：结论二）
4. 只要访问的为服务提供端（即：8001端地址），所有的降级处理方法都走服务提供端 ~~（如果服务提供端没有降级处理方法当我没说）~~
5. 只要访问的为服务调用端（即：80端地址），所有的降级处理方法都走服务调用端