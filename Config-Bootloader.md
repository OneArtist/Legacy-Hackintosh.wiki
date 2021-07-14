<div dir="rtl">
<h1>تنظیمات Bootloader</h1>
<p>&nbsp;</p>
<p><strong>توجه :</strong><em> با توجه به تفریحی بودن این پروژه اگر به هر دلیلی به کامپیوتر iMac یا MacBook و حتی کامپیوتر مجازی با سیستم&zwnj;عامل Mac OS دسترسی ندارید و نمی&zwnj;توانید کارهایی که در این مرحله گفته شده است را انجام دهید، می&zwnj;توانید از بوت&zwnj;لودر آماده&zwnj;ای که برای دانلود آماده کرده&zwnj;ام استفاده کرده&nbsp;و از این مرحله عبور کنید.</em></p>
<p><em>فقط به خاطر داشته باشید که بعد از نصب شدن Mac OS X باید مرحله&zwnj;ی مربوط به SMBIOS را انجام دهید تا از یک سریال اختصاصی برای کامپیوتر هکینتاش خود بهره ببرید زیرا در صورت استفاده از Apple ID به دلیل اینکه افراد زیادی ممکن است از این کانفیگ استفاده کنند، حساب اپل شما بن نشود.</em></p>
<p>&nbsp;</p>
<p><em>دانلود فایل آماده&zwnj;ی بوت&zwnj;لودر : <a href="https://github.com/OneArtist/Legacy-Hackintosh/raw/main/Clover-4988/Clover_With_Configs/EFI.zip">کلیک کنید!</a></em></p>
<p>&nbsp;</p>
<p>در این مرحله نیاز دارید تا با استفاده از یک کامپیوتر مک یا یک کامپیوتر مجازی که سیستم&zwnj;عامل Mac OS X نسخه&zwnj;ی ۱۰.۱۱ یا بالاتر را اجرا می&zwnj;کند&nbsp;اقدام به نصب و اجرای نرم&zwnj;افزار&nbsp;Clover configurator دارید.</p>
<p>پیشنهاد می&zwnj;کنم که از نسخه&zwnj;ای که در همین پروژه برای دانلود قرار گرفته استفاده کنید زیاد کاملترین سازگاری را با نسخه&zwnj;ی Clover 4988 دارد و نسخه&zwnj;های جدیدتر با توجه به اینکه پارامترهای متفاوتی دارند ممکن است باعث بروز اختلال در عملکرد این نسخه شوند.</p>
<p>&nbsp;</p>
<h2>فایل Config.Plist</h2>
<p>کلیه&zwnj;ی تنظیمات مربوط به بوت&zwnj;لودر در این فایل قرار دارند. برای همین بعد از دانلود Clover ابتدا فایل Config.Plist را از <a href="https://github.com/OneArtist/Legacy-Hackintosh/raw/main/Clover-4988/config.plist"><em><strong>اینجا دانلود</strong></em></a> و در مسیر زیر قرار دهید :</p>
<p dir="ltr">/EFI/Clover/</p>
<p>&nbsp;پس از اینکه فایل Config.Plist را در پوشه&zwnj;ی Clover کپی کردید آن را با نرم&zwnj;افزار Clover configurator باز کنید و با توجه به مواردی که گفته شده آن را تنظیم کنید :</p>
<p>&nbsp;</p>
<h3>بخش ACPI</h3>
<p>در این بخش با استفاده از گزینه&zwnj;ی List of patches، موارد زیر را اضافه کنید :</p>
<p dir="ltr">change SAT0 to SATA</p>
<p dir="ltr">change HDAS to HDEF</p>
<p align="center"><img src="https://raw.githubusercontent.com/OneArtist/Legacy-Hackintosh/main/Images/Image_001.png" width="650" height="355" /></p>
<p>&nbsp;</p>
<h3>بخش Boot</h3>
<p>در این بخش در قسمت Arguments باید این پارامتر را وارد کنید :</p>
<p dir="ltr">alcid=5</p>
<p>&nbsp;ابتدا دکمه&zwnj;ی + را زده و سپس در وردی ایجاد شده آن را بنویسید.</p>
<p align="center"><img src="https://raw.githubusercontent.com/OneArtist/Legacy-Hackintosh/main/Images/Image_002.png" width="650" height="355" /></p>
<p>&nbsp;</p>
<h3>بخش GUI</h3>
<p>در این بخش با توجه به مانیتوری که دارید باید رزولوشن متناسب را انتخاب کنید.</p>
<p>دقت داشته باشید که موس به صورت پیش&zwnj;فرض غیر فعال است و می&zwnj;توانید با زدن گزینه&zwnj;ی Enable در بخش موس آن را در منوی بوت&zwnj;لودر فعال کنید.</p>
<p>همچنین می&zwnj;توانید تم بوت&zwnj;لودر را از این بخش تغییر دهید. کافیست تم مورد نظر خود را دانلود و در پوشه&zwnj;ی themes کپی کنید و سپس از این بخش نام پوشه&zwnj;ی تم را وارد کنید.</p>
<p align="center"><img src="https://raw.githubusercontent.com/OneArtist/Legacy-Hackintosh/main/Images/Image_003.png" width="650" height="355" />&nbsp;</p>
<p>&nbsp;</p>
<h3>بخش Kernel and Kext Patches</h3>
<p>در این بخش باید چند گزینه فعال شود تا پردازنده و چیپ RTC مادربرد به درستی به سیستم&zwnj;عامل شناسانده شوند.</p>
<p>کافیست چک&zwnj;&zwnj;مارک&zwnj;های زیر را طبق عکس فعال کنید :</p>
<p dir="ltr">Apple RTC</p>
<p dir="ltr">AppleIntelCPUPM</p>
<p dir="ltr">Kernel PM</p>
<p align="center"><img src="https://raw.githubusercontent.com/OneArtist/Legacy-Hackintosh/main/Images/Image_004.png" width="650" height="355" /></p>
<p>&nbsp;</p>
<h3>&nbsp;بخش Rt Variables</h3>
<p>در این بخش باید بعد از تنظیم SMBIOS کد MLB را در بخش مربوطه کپی کنید. برای این کار ابتدا بخش بعدی را تنظیم و سپس طبق دستور العملی که در بخش بعدی گفته شده این قیمت را تکمیل کنید.</p>
<p align="center"><img src="https://raw.githubusercontent.com/OneArtist/Legacy-Hackintosh/main/Images/Image_005.png" width="650" height="355" /></p>
<p>&nbsp;</p>
<h3>بخش SMBIOS</h3>
<p>در ابتدا باید از طریق دکمه&zwnj;ای که در عکس مشخص شده مدل سخت&zwnj;افزاری مد نظر خود را انتخاب کنید، سخت&zwnj;افزاری که در این پروژه استفاده شده معادل یک iMac 12.1 است و از لیست مربوطه باید iMac 12.1 را انتخاب کنید.</p>
<p align="center"><img src="https://raw.githubusercontent.com/OneArtist/Legacy-Hackintosh/main/Images/Image_006.png" width="650" height="355" /></p>
<p>سپس برای اینکه مطمئن شوید که مشخصات ساختگی iMac 12.1 شما با یک مک واقعی شباهتی ندارد، با استفاده از دکمه&zwnj;ی Check Coverage استفاده کنید و در سایت اپل بررسی کنید که چنین مشخصاتی وجود نداشته باشد.</p>
<p align="center"><img src="https://raw.githubusercontent.com/OneArtist/Legacy-Hackintosh/main/Images/Image_007.png" width="650" height="355" /></p>
<p>سپس بررسی کردم و دیدم مشخصات ساختگی وجود خارجی ندارد و می&zwnj;توانم از آن برای کامپیوترم استفاده کنم. این کار برای جلوگیری از بن شدن Apple ID الزامی است.</p>
<p align="center"><img src="https://raw.githubusercontent.com/OneArtist/Legacy-Hackintosh/main/Images/Image_008.png" /></p>
<p>&nbsp;</p>
<p><strong>تنظیم کردن MLB بخش قبل&nbsp;:</strong> حال به صورت موقت فایل کانفیگ را ذخیره کنید و یک بار بسته و دوباره باز کنید و به بخش Rt Varibales رفته و از لیست پایین کد جلوی MLB را در کادر مشخص شده وارد کنید.</p>
<p>&nbsp;</p>
<h3>بخش System Parameters</h3>
<p>در این بخش گزینه&zwnj;ی Inject Kext را روی Yes قرار دهید.</p>
<p align="center"><img src="https://raw.githubusercontent.com/OneArtist/Legacy-Hackintosh/main/Images/Image_009.png" width="650" height="355" /></p>
<p>حال کافیست تنظیمات اعمال شده را ذخیره کنید و کار کانفیگ فایل Config.Plist به اتمام می&zwnj;رسد.</p>
<p>&nbsp;</p>
<h1>افزودن درایورها و Kextهای مورد نیاز</h1>
<h3>کپی درایورها</h3>
<p>تمامی درایورهایی که دانلود کرده&zwnj;اید را از حالت فشرده خارج کنید و در مسیرهای زیر کپی کنید :</p>
<p dir="ltr">/EFI/Drivers/UEFI</p>
<p dir="ltr">/EFI/Drivers/BIOS</p>
<p align="center"><img src="https://raw.githubusercontent.com/OneArtist/Legacy-Hackintosh/main/Images/Image_010.png" width="650" height="355" /></p>
<p>&nbsp;</p>
<h3>کپی فایل&zwnj;های Kext</h3>
<p>حال کافیست تمامی Kextهای مربوط&nbsp;به این پروژه به جز فایل&nbsp;ALXEthernet را در مسیر زیر کپی کنید :</p>
<p dir="ltr">/EFI/Kexts/Other/</p>
<p align="center"><img src="https://raw.githubusercontent.com/OneArtist/Legacy-Hackintosh/main/Images/Image_011.png" width="650" height="355" /></p>
<p><strong>توضیحات :</strong> نصب و راه&zwnj;اندازی&nbsp;درایور&nbsp;ALXEthernet باید بعد از نصب سیستم&zwnj;عامل و توسط نرم&zwnj;افزار DPCI Manager انجام پذیرد، لذا کپی کردن آن در پوشه&zwnj;ی Kext بوت&zwnj;لودر هیچ تاثیری در راه&zwnj;اندازی آن ندارد و راه&zwnj;اندازی نخواهد شد.</p>
<p>&nbsp;</p>
<p>با انجام مراحل بالا، کانفیگ فایل Config.Plist و Boot Loader به اتمام می&zwnj;رسد و آماده&zwnj;ی بوت کردن سیستم&zwnj;عامل است.</p>
</div>