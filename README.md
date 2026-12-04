**CustomSetting (Options Pattern) in ASP.NET Core**
appsettings.json ထဲက setting တွေကို C# class တစ်ခုနဲ့ ချိတ်ပြီး Strongly-typed အဖြစ် သန့်သန့်ရှင်းရှင်း ခေါ်သုံးတဲ့ ပုံစံပါ။

**ဘာလို့ သုံးသင့်တာလဲ?**
စာလုံးပေါင်းမှားမှာ မပူရဘူး (Type-Safety): _config["Jwt:SecretKey"] လို string နဲ့ လိုက်ခေါ်စရာမလိုဘဲ _settings.SecretKey လို property နဲ့ တိုက်ရိုက်ခေါ်နိုင်လို့ Code ရေးနေရင်းနဲ့တင် (Compile-time မှာ) အမှားကို တန်းသိနိုင်တယ်။

**Code ပြန်ပြင်၊ Rebuild လုပ်စရာမလိုဘူး**: Dev, UAT, Production အလိုက် မတူတဲ့ API URL တွေ၊ Timeout တွေ၊ Feature Flag တွေကို appsettings.json ထဲမှာပဲ အလွယ်တကူ ဝင်ပြောင်းလိုက်ရုံပဲ။

**DI နဲ့ Unit Test ရေးရတာ ပိုလွယ်တယ်**: လိုအပ်တဲ့ Service ထဲကို IOptions<CustomSetting> နဲ့ တိုက်ရိုက် Inject လုပ်သုံးနိုင်သလို Unit Test မှာလည်း Config အတု (Mock) လုပ်ပြီး စမ်းရတာ အဆင်ပြေတယ်။

**App စတက်ချိန်မှာတင် Config စစ်နိုင်တယ် (Validation)**: မဖြစ်မနေပါရမယ့် Setting တစ်ခုခု ကျန်နေရင် Runtime ကျမှ Error တက်တာမျိုး မဖြစ်အောင် ValidateOnStart နဲ့ App စ run ချိန်မှာတင် ကြိုစစ်ထားလို့ရတယ်။

**ဘယ်အချိန်မှာ သုံးသင့်လဲ?****
Code ကို ပြန်ပြင်ပြီး Deploy ထပ်လုပ်စရာမလိုဘဲ တန်ဖိုးတွေကို အလွယ်တကူ ပြောင်းချင်တဲ့အခါ သုံးပါတယ်။

**Environment အလိုက် မတူတဲ့အရာတွေ**: Dev / UAT / Live အလိုက် ပြောင်းတဲ့ Base URL တွေ၊ File Upload Path တွေ၊ SMTP (Email) Server တွေ။

**Third-Party API & Keys ေတွ**: Payment Gateway, SMS Service, Firebase စတာတွေရဲ့ Endpoint URL, Client ID နဲ့ Timeout အချိန်တွေ။

JWT & Security Settings: Token Expire Time, Secret Key, Issuer နဲ့ Audience တန်ဖိုးတွေ။

App Rules & Limits: OTP သက်တမ်း (ဥပမာ- 3 minutes)၊ Max Login Retry Count (ဥပမာ- 5 ကြိမ်)၊ Page Size Limit စတဲ့ နောက်ပိုင်း ပြောင်းလဲနိုင်တဲ့ ကိန်းဂဏန်းတွေ။

Feature Flags: Feature တစ်ခုကို လိုအပ်သလို ဖွင့်/ပိတ် (true/false) လုပ်ချင်တဲ့အခါ။

**ဘယ်အချိန်မှာ မသုံးသင့်ဘူးလဲ?**
ဘယ်တော့မှ မပြောင်းတော့မယ့် ပုံသေတန်ဖိုးတွေ: Code ထဲမှာ const နဲ့ပဲ ရေးထားတာ ပိုရှင်းပါတယ်။

Admin UI ကနေ ခဏခဏ ဝင်ပြင်ရမယ့် Dynamic Settings တွေ: Config file ထဲ မထည့်ဘဲ Database table ထဲမှာ သိမ်းတာ ပိုသင့်တော်ပါတယ်။
