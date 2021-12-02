I sincerely hope these notes help you gain knowledge, improve your skills, pass the certification exam or whatever your goal is, as much as they help me.

# Resources

- [AWS Certification](https://aws.amazon.com/certification/)
- [AWS Certified Solutions Architect - Associate](https://aws.amazon.com/certification/certified-solutions-architect-associate/)
- [AWS Certified Solutions Architect - Associate
(SAA-C02) - Official Exam Guide](https://d1.awsstatic.com/training-and-certification/docs-sa-assoc/AWS-Certified-Solutions-Architect-Associate_Exam-Guide.pdf)
- [AWS Training and Certification Events](https://aws.amazon.com/training)
- [AWS Technical Essentials - Free Training](https://explore.skillbuilder.aws/learn/course/external/view/elearning/1851/)
- [AWS Power Hour: Architecting](https://pages.awscloud.com/traincert-twitch-power-hour-architecting.html)
- [AWS Whitepapers & Guides](https://aws.amazon.com/whitepapers)
- [AWS FAQs](https://aws.amazon.com/faqs/)
- [Tech Study Slack](https://techstudyslack.com/)

# AWS Certifications

There are four main difficulty levels:

1. **Foundational**: fundamental AWS Cloud and industry knowledge.

    - [Cloud Practitioner](https://aws.amazon.com/certification/certified-cloud-practitioner/)

2. **Associate**: experience solving problems and implementing solutions using AWS.
  
    - [Architect](https://aws.amazon.com/certification/certified-solutions-architect-associate/)
    - [Developer](https://aws.amazon.com/certification/certified-developer-associate/)
    - [SysOps](https://aws.amazon.com/certification/certified-sysops-admin-associate/)

3. **Professional**: design, operate and troubleshoot solutions using AWS.

    - [Architect](https://aws.amazon.com/certification/certified-solutions-architect-professional/)
    - [DevOps](https://aws.amazon.com/certification/certified-devops-engineer-professional/)

4. **Specialty**: technical experience in the domain specified in the exam.

    - [Security](https://aws.amazon.com/certification/certified-security-specialty/)
    - [Advanced Networking](https://aws.amazon.com/certification/certified-advanced-networking-specialty/)
    - [Database](https://aws.amazon.com/certification/certified-database-specialty/)
    - [Data Analytics](https://aws.amazon.com/certification/certified-data-analytics-specialty/)
    - [Machine Learning](https://aws.amazon.com/certification/certified-machine-learning-specialty/)

![Available AWS Certifications](https://github.com/OperacionalTI/blog/blob/main/images/aws-certifications.png)

My recommended learning path:

1. [AWS Solutions Architect Associate](https://aws.amazon.com/certification/certified-solutions-architect-associate/)
2. [AWS Developer Associate](https://aws.amazon.com/certification/certified-developer-associate/)
3. [AWS SysOps Administrator Associate](https://aws.amazon.com/certification/certified-sysops-admin-associate/)
4. [AWS Solutions Architect Professional](https://aws.amazon.com/certification/certified-solutions-architect-professional/)
5. [AWS DevOps Engineer Professional](https://aws.amazon.com/certification/certified-devops-engineer-professional/)
6. [AWS Security Specialty](https://aws.amazon.com/certification/certified-security-specialty/)
7. [AWS Advanced Networking Specialty](https://aws.amazon.com/certification/certified-advanced-networking-specialty/)

# AWS Accounts

AWS Account is a container for **identities** and **resources**. When creating a new AWS Account:

- It requires you to provide a **unique e-mail** address (but you can use +aliases, like you+aws1@mail.com, you+aws2@mail.com, ..)
- It's also required a *credit card number**.

The credit card is used for you to pay for any billable resource launched into your account. On AWS you pay for what you consume, a.k.a pay as you go. So, if you use a billable service for two minutes, than you pay for two minutes of that service.
AWS have several of its services offered under free tier, so if you don't consume those services more than it's allowed by their free tiers, you won't be charged.

The e-mail address is used to create a special kind of identity known as **account root user**. This account can't be restricted and has access to every resource and can perform any action on them inside your account. AWS has the **Identity and Access Management - IAM** service, that can be used to create **users**, **groups**, and **roles** with _FULL_ or _LIMITED_ permissions.

It's not possible to access resources or identities on other accounts from your account, unless it's allowed on those other accounts. It's also not possible for other identities to access your account, unless you permit it.

You should avoid at all cost to use the account root user and it's recommended to use separate accounts for separate environments, like DEV, STAGE, PROD, or even teams, products, or clients.

Don't forget to set a [MFA - Multi Factor Authentication](https://aws.amazon.com/iam/features/mfa/) for the account root user and also for any new user created on IAM.
It's also recommended to [create a billing alarm](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/monitor_estimated_charges_with_cloudwatch.html), setting contact billing information and also the billing alarm on Cloud Watch.

> A system can operate from inside one AWS account, but a system could also operate on many AWS accounts.
