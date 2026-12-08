# AWS / API Gateway / API Gateway Custom Domain TLS Version

## Quick Info

| | |
|-|-|
| **Plugin Title** | API Gateway Custom Domain TLS Version |
| **Cloud** | AWS |
| **Category** | API Gateway |
| **Description** | Ensure API Gateway custom domains are using current minimum TLS version. |
| **More Info** | A security policy is a predefined combination of minimum TLS version and cipher suite offered by Amazon API Gateway. Choose either a TLS version 1.3 security policy. |
| **AWS Link** | https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-custom-domain-tls-version.html |
| **Recommended Action** | Modify API Gateway custom domain security policy and specify new TLS 1.3 version. |

Note: If you change your security policy, it takes about 15 minutes for the update to complete. You can monitor the lastUpdateStatus of your custom domain name. As your custom domain name updates, the lastUpdateStatus is PENDING and when it completes, it will be AVAILABLE. When you use a security policy that starts with SecurityPolicy_, you must also turn on endpoint access mode. For more information, see Endpoint access mode.

## Detailed Remediation Steps
1. Log in to the AWS Management Console.
2. On the console home page, enter "API Gateway" in the search bar at the top and select **API Gateway** from the results. </br> <img src="/resources/aws/apigateway/api-gateway-custom-domain-tls-version/step1.png"/>
3. In the main navigation pane, choose **Custom domain names** and select and open the custom domain name flagged in the scan results. </br> <img src="/resources/aws/apigateway/api-gateway-custom-domain-tls-version/step2.png"/>
4. Under the **Endpoint configuration** section choose **Edit**. </br> <img src="/resources/aws/apigateway/api-gateway-custom-domain-tls-version/step3.png"/>
5. For **Security policy**, select a new policy from **TLS 1.3 recommended**. </br> <img src="/resources/aws/apigateway/api-gateway-custom-domain-tls-version/step4.png"/>
6. For **Endpoint access mode,** choose **Strict(recommended)**. </br> <img src="/resources/aws/apigateway/api-gateway-custom-domain-tls-version/step5.png"/>
7. Choose **Save changes**. </br> <img src="/resources/aws/apigateway/api-gateway-custom-domain-tls-version/step6.png"/>
7. Repeat steps 3 - 6 for every API Gateway custom domains flagged in the scan results, and in every Region where flagged APIs exist.