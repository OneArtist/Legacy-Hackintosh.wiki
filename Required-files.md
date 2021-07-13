<div dir="rtl">
<h1>فایل&zwnj;های مورد نیاز</h1>
<p>برای اینکه بتوانید روی سخت&zwnj;افزار معرفی شده در این پروژه مکینتاش را اجرا کنید باید از فایل&zwnj;هایی که در ادامه معرفی شده است استفاده کنید.</p>
<p>دقت داشته باشید که به روز رسانی یا تغییر در فایل&zwnj;ها در آینده وارد این پروژه شده و آن را به&zwnj;روز رسانی خواهم کرد.</p>
<p>&nbsp;</p>
<h2>Bootloader</h2>
<p>در این پروژه از Clover Bootloadr نسخه&zwnj;ی 4988 استفاده شده که آخرین نسخه با پشتیبانی از Mac OS X Mavericks 10.9 است.</p>
<p>این بوت&zwnj;لودر می&zwnj;تواند نسخه&zwnj;های Mac OS X Yosemite 10.10 و Mac OS X El Capitan 10.11 را نیز به راحتی Boot کند.</p>
<p><span style="color: #ff0000;"><strong>نکته : برای نسخه&zwnj;های macOS Seirra 10.12 و macOS HighSierra 10.13 باید تغییرات فنی در BootLoader اعمال شود تا بتوان این دو نسخه را با Clover Bootloader 4988 اجرا کرد.</strong></span></p>
<p>&nbsp;</p>
<p><strong>دانلود Clover Bootloader نسخه&zwnj;ی 4988 : <a href="https://github.com/OneArtist/Legacy-Hackintosh/raw/main/Clover-4988/EFI.zip"><em>کلیک کنید</em></a></strong></p>
<p>&nbsp;</p>
<h2>EFI Drivers</h2>
<p>برای اینکه بتوان از بوت&zwnj;لودر به خوبی استفاده کرد بسته به مشخصات سخت&zwnj;افزار باید از یک سری درایورهای EFI استفاده کرد تا برخی قابلیت&zwnj;ها به بوت&zwnj;لودر افزوده شود.</p>
<p>&nbsp;</p>
<h3>درایورهای عمومی بوت&zwnj;لودر</h3>
<p>این درایوها برای راه&zwnj;اندازی اولیه&zwnj;ی بوة&zwnj;لودر نیاز هستند و برخی عملکردهای اولیه را امکان&zwnj;پذیر می&zwnj;کنند و بین تمامی سیستم&zwnj;هایی که از بوت&zwnj;لودر Cloverاستفاده می&zwnj;کنند مشترک هستند.</p>
<p>&nbsp;</p>
<p><strong>دانلود درایورهای عمومی : <em><a href="https://github.com/OneArtist/Legacy-Hackintosh/raw/main/Drivers/Generic%20Drivers.zip">کلیک کنید</a></em></strong></p>
<p>&nbsp;</p>
<h3>درایور مدیریت Ram</h3>
<p>سیستم&zwnj;عامل مکینتاش با توجه به اینکه قرار است روی سخت&zwnj;افزاری غیر رسمی اجرا شود ممکن است نتواند رم سیستم را به درستی پیکربندی کند که در نهایت ممکن است به کرنل پنیک یا کاهش پرفورمنس نهایی سیستم منجر شود.</p>
<p>یکی از بهترین درایورهای مدیریت رم برای این کار&nbsp;AptioMemoryFix-64.efi است که می&zwnj;توانید از این بخش دانلود و استفاده کنید.</p>
<p>&nbsp;</p>
<p><strong>دانلود&nbsp;AptioMemoryFix-64.efi : <em><a href="https://github.com/OneArtist/Legacy-Hackintosh/raw/main/Drivers/AptioMemoryFix-64.efi.zip">کلیک کنید</a></em></strong></p>
<p>&nbsp;</p>
<h3>درایورهای صفحه&zwnj;کلید و موس</h3>
<p>گاهی ممکن است Clover نتواند موس و کیبرد متصل به کامپیوتر را به خوبی شناسایی کند، برای همین بهتر است که از این درایورها برای رفع این مشکل استفاده کنید.</p>
<p>در حالت عادی این درایورها هیچ تداخلی با موس و کیبرد پشتیبانی شده ندارند اما اگر به هر دلیل اختلالی ایجاد شود می&zwnj;توانند آن را مدیریت و باعث شوند بوت&zwnj;لودر به خوبی اجرا شود.</p>
<p>&nbsp;</p>
<p><strong>دانلود درایورهای کیبرد و موس : <em><a href="https://github.com/OneArtist/Legacy-Hackintosh/raw/main/Drivers/Mouse%20and%20Keyboard%20Drivers.zip">کلیک کنید</a></em></strong></p>
<p>&nbsp;</p>
<h3>درایورهای مربوط به کارت&zwnj;گرافیک</h3>
<p>دو فایل وجود دارد که برای استفاده از گرافیک&zwnj;های قدیمی یا انویدیا پیشنهاد می&zwnj;شوند، اولی&nbsp;EmuVariableUefi.efi است که برای رفع برخی اختلالات که ممکن است حین خاموش یا روشن شدن سیستم و یا خواندن اطلاعات از روی Nvram به وجود آید کاربرد دارد و دیگری&nbsp;CsmVideoDxe.efi است که برای تنظیم رزولوشن مناسب با مانیتور در هنگام رندر المانهای گرافیکی بوت&zwnj;لودر کاربرد دارد.</p>
<p>البته&nbsp;CsmVideoDxe.efi روی گرافیک GT 9400 و مدل&zwnj;های مشابه به دلیل داشتن رزولوشن پیشفرض پایین نمی&zwnj;تواند روی مانیتورهای FullHD یا بالاتر رزولوشن را افزایش دهد اما در کارت گرافیک&zwnj;های جدیدتر به خوبی این کار را انجام می&zwnj;دهد.</p>
<p>&nbsp;</p>
<p><strong>دانلود درایورهای گرافیک : <em><a href="https://github.com/OneArtist/Legacy-Hackintosh/raw/main/Drivers/Graphic%20Drivers.zip">دانلود کنید</a></em></strong></p>
<p>&nbsp;</p>
<h3>درایور فایل سیستم</h3>
<p>سیستم&zwnj;عامل مکینتاش به شکل پیشفرض از فایل&zwnj;سیستم HFS Plus استفاده می&zwnj;کند و بوت&zwnj;لودر برای اینکه بتواند پارتیشن&zwnj;های HFS را ببیند به این درایور نیاز دارد.</p>
<p>همچنین برای اینکه بتوانید از نسخه&zwnj;های macOS HighSierra 10.13 و بالاتر استفاده کنید باید از درایور فایل سیستم APFS در کنار درایور HFS استفاده کنید.</p>
<p>&nbsp;</p>
<p><strong>دانلود درایورهای HFS و APFS : <em><a href="https://github.com/OneArtist/Legacy-Hackintosh/raw/main/Drivers/FileSystem%20Drivers.zip">کلیک کنید</a></em></strong></p>
<p>&nbsp;</p>
<h3>درایور مربوط به پارتیشن&zwnj;ها</h3>
<p>گاهی ممکن است بوت&zwnj;لودر نتواند پارتیشن&zwnj;های سیستم&zwnj;عامل را ام هم تفکیک کند و برای مثال شما در منوی آن به ریکاوری دسترسی نخواهید داشت. برای همین از این درایور استفاده می&zwnj;شود که در صورت در دسترس بودن پارتیشن ریکاوری، آن را نمایش دهد.</p>
<p>&nbsp;</p>
<p><strong>دانلود درایور پارتیشن : <em><a href="https://github.com/OneArtist/Legacy-Hackintosh/raw/main/Drivers/PartitionDxe.efi.zip">کیلک کنید</a></em></strong></p>
<p>&nbsp;</p>
<h2>Kext Files</h2>
<p>فایل&zwnj;های Kext در واقع برخی اکستنشن&zwnj;های مربوط به کرنل سیستم&zwnj;عامل هستند که پشتیبانی از یک قطعه&zwnj;ی سخت&zwnj;افزاری یا عملکرد را به سیستم&zwnj;عامل اضافه می&zwnj;کنند.</p>
<p>این کار به ما اجازه می&zwnj;دهد بتوانیم برخی بخش&zwnj;های پشتیبانی نشده را به سیستم&zwnj;عامل اضافه کنیم.</p>
<p>&nbsp;</p>
<h3>Lilu Kext</h3>
<p>این یک اکستنشن پیشنیاز برای استفاده&zwnj;ی سایر Kextهای استفاده شده در این پروژه است. بدون این فایل نمی&zwnj;توانید اکثر Kextهای موجود در این پروژه را راه اندازی کنید.</p>
<p>&nbsp;</p>
<p><em><a href="https://github.com/OneArtist/Legacy-Hackintosh/raw/main/Kext-Files/Lilu.kext.zip"><strong>لینک دانلود</strong></a></em></p>
<p>&nbsp;</p>
<h3>AppleALC Kext</h3>
<p>این اکستنشن برای راه&zwnj;اندازی چیپ صوتی مادربرد کاربرد دارد و بدون آن سیستم&zwnj;عامل توانایی شناسایی و کارکردن با چیپ صوتی را نخواهد داشت.</p>
<p>&nbsp;</p>
<p><em><a href="https://github.com/OneArtist/Legacy-Hackintosh/raw/main/Kext-Files/AppleALC.kext.zip"><strong>لینک دانلود</strong></a></em></p>
<p>&nbsp;</p>
<h3>WhateverGreen Kext</h3>
<p>این اکستنشن تمامی پیش&zwnj;نیازهای مربوط به راه&zwnj;اندازی صحیح کارت&zwnj;&zwnj;گرافیگ را مهیا می&zwnj;کند. خبر خوب اینکه اکثر کارهایی که انجام میدهد به شکل خودکار هستند و شما نیازی ندارید که تنظیم یا کار خاصی را انجام دهید.</p>
<p>&nbsp;</p>
<p><a href="https://github.com/OneArtist/Legacy-Hackintosh/raw/main/Kext-Files/WhateverGreen.kext.zip"><em><strong>لینک دانلود</strong></em></a></p>
<p>&nbsp;</p>
<h3>VirtualSMC Kext</h3>
<p>این اکستنشن در واقع شبیه ساز چیپ SMC محصولات رسمی اپل است که به صورت یک اکستنشن درآمده و باعث می&zwnj;شود که سیستم&zwnj;عامل فریب خورده و اجازه&zwnj;ی اجرا شدن روی سخت&zwnj;افزارهای غیر رسمی را صادر کند.</p>
<p>بدون این اکستنشن نمی&zwnj;توانید سیستم&zwnj;عامل را Boot کنید.</p>
<p>&nbsp;</p>
<p><strong>نکته : این اکستنشن دارای دو فایل کمکی است که باید هر سه فایل را استفاده کنید.</strong></p>
<p><a href="https://github.com/OneArtist/Legacy-Hackintosh/raw/main/Kext-Files/VirtualSMC.Kext.zip"><em><strong>لینک دانلود</strong></em></a></p>
<p>&nbsp;</p>
<h3>VoodooPS2Controller Kext</h3>
<p>مادربردی که در این پروژه استفاده می&zwnj;شود دارای دو پورت PS/2 برای موس و کیبرد است. متاسفانه این پورت در Mac OS X پشتیبانی نمی&zwnj;شود و با استفاده از این اکستنشن می&zwnj;توانید آن را فعال کنید.</p>
<p>این اکستنشن به شما کمک می&zwnj;کند که اگر از کیبرد و یا موس با پورت PS/2 استفاده می&zwnj;کنید دیگر نیازی به هزینه کردن برای خردی موس و کیبرد USB نداشته باشید زیرا قرار است این پروژه اقتصادی باشد. ;)</p>
<p>&nbsp;</p>
<p><a href="https://github.com/OneArtist/Legacy-Hackintosh/raw/main/Kext-Files/VoodooPS2Controller.kext.zip"><em><strong>لینک دانلود</strong></em></a></p>
<p>&nbsp;</p>
<h3>ALXEthernet Kext</h3>
<p>کارت شبکه&zwnj;ی این مادربرد در Mac OS X پشتیبانی نمی&zwnj;شود، و برای راه&zwnj;اندازی آن از اکستنشن&nbsp;ALXEthernet استفاده خواهیم کرد.</p>
<p>&nbsp;</p>
<p>نکته: روش نصب این اکستنشن با موارد دیگر متفاوت است که در بخش مربوطه آن را توضیح خواهم داد.</p>
<p><a href="https://github.com/OneArtist/Legacy-Hackintosh/raw/main/Kext-Files/78938-ALXEthernet-v1.0.2.kext.zip"><em><strong>لینک دانلود</strong></em></a></p>
<p>&nbsp;</p>
<h2>نرم&zwnj;افزارهای مورد نیاز</h2>
<h3>نرم&zwnj;افزار DPCI Manager</h3>
<p>این برنامه در نسخه&zwnj;های قدیمی Mac OS X می&zwnj;تواند لیست سخت&zwnj;افزارهای شناسایی شده و یا نشده را نمایش دهد، همچنین می&zwnj;توانید از طریق آن Kextهای مورد نیاز را نصب کنید.</p>
<p>&nbsp;</p>
<p><a href="https://github.com/OneArtist/Legacy-Hackintosh/raw/main/Applications/DPCIManager_ML.zip"><em><strong>لینک دانلود</strong></em></a></p>
<p>&nbsp;</p>
<h3>نرم&zwnj;افزار EFI Mounter</h3>
<p>با استفاده از این نرم&zwnj;افزار می&zwnj;توانید پارتیشن EFI سیستم&zwnj;عامل Mac OS X را Mount کرده و اقدام به کپی فایل&zwnj;های بوت&zwnj;لودر در آن کنید.</p>
<p>&nbsp;</p>
<p><a href="https://github.com/OneArtist/Legacy-Hackintosh/raw/main/Applications/14839-EFI%20Mounter-v2.zip"><em><strong>لینک دانلود</strong></em></a></p>
<p>&nbsp;</p>
<h3>نرم&zwnj;افزار&nbsp;Clover Configurator</h3>
<p>با استفاده از این نرم&zwnj;افزار می&zwnj;توانید فایل Config.Plist را به راحتی و با استفاده از رابط کاربری ویرایش کنید.</p>
<p>&nbsp;</p>
<p><a href="https://github.com/OneArtist/Legacy-Hackintosh/raw/main/Applications/CCG.zip"><em><strong>لینک دانلود</strong></em></a></p>
</div>