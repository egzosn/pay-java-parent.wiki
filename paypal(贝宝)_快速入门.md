# 快速入门
### 配置paypal信息
```
package com.paypal.test.config;

import com.egzosn.pay.common.api.PayService;
import com.egzosn.pay.common.http.HttpConfigStorage;
import com.egzosn.pay.paypal.api.PayPalConfigStorage;
import com.egzosn.pay.paypal.api.PayPalPayService;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class PayPalConfig {

	@Value("${paypal.isTest}")
	private Boolean isTest;

	@Value("${paypal.client.id}")
	private String clientId;

	@Value("${paypal.client.secret}")
	private String clientSecret;

	@Value("${paypal.success-url}")
	private String successUrl;

	@Value("${paypal.cancel-url}")
	private String cancelUrl;

	@Bean
	public PayService getPayPalService(){
		PayService payService=new PayPalPayService(getPayPalConfigStorage());
		payService.setRequestTemplateConfigStorage(getHttpConfigStorage());
		return payService;
	}

	@Bean
	public PayPalConfigStorage getPayPalConfigStorage(){
		PayPalConfigStorage configStorage=new PayPalConfigStorage();
		configStorage.setClientID(clientId);
		configStorage.setClientSecret(clientSecret);
		configStorage.setTest(isTest);
		configStorage.setReturnUrl(successUrl);
		configStorage.setCancelUrl(cancelUrl);
		return configStorage;
	}

	@Bean
	public HttpConfigStorage getHttpConfigStorage(){
		HttpConfigStorage httpConfigStorage=new HttpConfigStorage();
		httpConfigStorage.setMaxTotal(300);
		httpConfigStorage.setDefaultMaxPerRoute(30);
		return httpConfigStorage;
	}
}

```

### yml配置信息代码展示
```
paypal:
  isTest: true  #是否开启沙盒环境测试
  success-url: http://localhost:8080/paypal/success #成功后返回的url(使用的是异步通知地址的兼容做法)
  cancel-url: http://localhost:8080/paypal/cancel #取消付款的回调url
  client:
    id: 你的clientId
    secret: 你的secret
```

### spring mvc代码展示
```
package com.paypal.test.controller.paypal;

import com.egzosn.pay.common.api.PayService;
import com.egzosn.pay.common.bean.DefaultCurType;
import com.egzosn.pay.common.bean.MethodType;
import com.egzosn.pay.common.bean.PayOrder;
import com.egzosn.pay.paypal.bean.PayPalTransactionType;
import com.paypal.test.util.StringUnits;
import java.io.IOException;
import java.math.BigDecimal;
import java.util.Map;
import javax.servlet.http.HttpServletRequest;
import lombok.extern.slf4j.Slf4j;
import org.apache.commons.collections4.queue.PredicatedQueue;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RequestMapping("/paypal")
@Slf4j
@RestController
public class PaypalController {

	@Autowired
	private PayService service;

	@RequestMapping("/pay")
	public String pay() {
		log.info("Payment initiated by user.");
		PayOrder payOrder = new PayOrder("subject say something", "Order payment", new BigDecimal(4),
			StringUnits.getUUID(),
			PayPalTransactionType.sale);
		payOrder.setCurType(DefaultCurType.USD);
		Map orderInfo = service.orderInfo(payOrder);
		String result=service.buildRequest(orderInfo, MethodType.POST);
		log.info("result:{}",result);
		return result;
	}

	@RequestMapping("/cancel")
	public Object cancel(HttpServletRequest request){
		Map<String,Object> map=StringUnits.getRequestValue(request);
		return "You have cancelled the payment.";
	}


	@RequestMapping("/success")
	public Object success(HttpServletRequest request) throws IOException {
		Map<String,Object> params=service.getParameter2Map(request.getParameterMap(),request.getInputStream());
		if(service.verify(params)){
			log.info("Congratulations,payment sucessful.");
			//做逻辑处理
			return "Congratulations,payment sucessful.";
		}
		return "It's a pity that the payment failed.";
	}
}

```