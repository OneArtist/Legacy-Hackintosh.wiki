<div dir="rtl">
<h1>کانفیگ ثانویه - بدون استفاده از اکستنشن&zwnj;های خانواده&zwnj;ی Lilu</h1>
<p>با توجه به اینکه اکستنشن&zwnj;های خانواده&zwnj;ی Lilu جدید هستند و ما در کانفیگ اول از Clover Bootloader 4988 استفاده می&zwnj;کنیم که یک نسخه&zwnj;ی قدیمی محسوب می&zwnj;شود، گاهی حین بوت سیستم&zwnj;عامل ممکن است اکستنشن&zwnj;های Lilu و VirtualSMC فرایند بوت را دچار اختلال کنند. لذا برای رفع این مشکل&nbsp;من کانیفگی دیگری با تنظیمات کمی متفاوت از تنظیمات اول ساختم تا این مشکل رفع شود.</p>
<p>در تنظیمات جدید قرار است از Lilu.Kext استفاده نشود و از طرفی Lilu پیش&zwnj;نیاز سایر Kextهای این خانواده است برای همین باید از Kextهای جایگزین برای راه اندازی بخش&zwnj;هایی که توسط Kextهای خانواده&zwnj;ی Lilu راه&zwnj;اندازی می&zwnj;شدند استفاده شود.</p>
<p>در کانفیگ دوم به جای VirtualSMC از FakeSMC استفاده می&zwnj;کنیم.&nbsp;همچنین برای راه&zwnj;اندازی چیپ صوتی از اکستنشن VoodooHDA استفاده خواهیم کرد.</p>
<p><strong>نکته :</strong>&nbsp;برای استفاده از اکستنشن VoodooHDA باید مثل مراحل نصب اکستنشن کارت شبکه با استفاده از برنامه&zwnj;ی DPCI Manager انجام شود.</p>
<p>تفاوت بعدی این است که باید بوت آرگومان alcid=5 حذف شود.</p>
<p>سایر موارد هیچ تفاوتی با کانفیگ اول ندارد.</p>
<p>&nbsp;</p>
<p>شما می&zwnj;توانید به شکل دستی فایل&zwnj;ها و تنظیمات را تغییر دهید و یا اینکه از فایل آماده&zwnj;ی بوت&zwnj;لودر استفاده کنید. البته همانطوری که گفته شد، فایل VoodooHDA باید از طریق برنامه&zwnj;ی DPCI Manager و مشابه با مراحل نصب اکستنشن کارت شبکه انجام شود.</p>
<p>&nbsp;</p>
<p><em><strong><a href="https://github.com/OneArtist/Legacy-Hackintosh/raw/main/Kext-Files/VoodooHDA.kext-2.9.0d10.zip">دانلود FakeSMC</a></strong></em></p>
<p><em><strong><a href="https://github.com/OneArtist/Legacy-Hackintosh/raw/main/Kext-Files/VoodooHDA.kext-2.9.0d10.zip">دانلود VoodooHDA</a></strong></em></p>
<p>&nbsp;</p>
<p><a href="https://github.com/OneArtist/Legacy-Hackintosh/raw/main/Clover-4988/Clover-Second/EFI.zip"><em><strong>دانلود فایل از پیش آماده&zwnj;ی کانفیگ ثانویه</strong></em></a></p>
</div>