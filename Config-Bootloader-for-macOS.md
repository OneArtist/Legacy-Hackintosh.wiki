<div dir="rtl">
<h1>کانفیگ Bootloader برای نصب macOS 10.12 و بالاتر</h1>
<p>برای اینکه بتوانید نسخه&zwnj;های جدیدتر macOS را راه&zwnj;اندازی کنید باید از نسخه&zwnj;ی جدید بوت&zwnj;لودر استفاده کنید. هرچند می&zwnj;توان از بوت&zwnj;لودر قبلی برای این منظور استفاده کرد ولی به هیچ عنوان چنین کاری را پیشنهاد نمی&zwnj;کنم، چرا که نسخه&zwnj;های جدید بوت&zwnj;لودر بسیاری از مشکلات و ناسازگاری&zwnj;هایی که برای اجرای سیستم&zwnj;عامل macOS Sierra 10.12 و بالاتر وجود دارند را رفع کرده&zwnj;اند.</p>
<p>&nbsp;</p>
<p>مزایای استفاده از Clover Bootloader 5138</p>
<p>توسعه&zwnj;دهندگان Clover در نسخه&zwnj;های اخیر برای اینکه بتوانند نهایت سازگاری و پرفورمنس را در این بوت&zwnj;لودر به&zwnj;دست بیاورند، Clover را با پروژه&zwnj;ی OpenCore Bootloader ادغام کرده&zwnj;اند.</p>
<p>این ادغام به این شکل است که Clover در هسته&zwnj;ی خود از قدرت و توانایی&zwnj;های OpenCore استفاده می&zwnj;کند ولی در عمل هنوز سادگی و کاربر پسند بودن خود را حفط کرده است.</p>
<p>از طرفی سیستم قدرتمند مدیریت Ram بوت&zwnj;لودر OpenCore به Clover نیز اضافه شده و از این حیث پایداری و توانایی&zwnj;های بیشتری را به کاربر ارائه می&zwnj;دهد.</p>
<p>&nbsp;</p>
<p>دانلود Clover Bootloader 5138 : <em><strong><a href="https://github.com/OneArtist/Legacy-Hackintosh/blob/main/Clover-5138/EFI.zip">کلیک کنید</a></strong></em></p>
<p>&nbsp;</p>
<p>اکستنشن&zwnj;های (Kext) مورد نیاز</p>
<p>از بخش فایل&zwnj;های مورد نیاز این موارد را دانلود کنید :</p>
<p>اکستنشن&zwnj;های خانواده&zwnj;ی Lilu یعنی :</p>
<p>Lilu Kext /&nbsp;AppleALC Kext /&nbsp;WhateverGreen Kext /&nbsp;VirtualSMC Kext</p>
<p>&nbsp;</p>
<p>اکستنشن&nbsp;VoodooPS2Controller Kext</p>
<p>&nbsp;</p>
<p>برای کارت شبکه باید از درایور جدید&nbsp;AtherosL1cEthernet kext استفاده کنید. درایور قبلی فقط با نسخه&zwnj;های قدیمی سازگار می&zwnj;باشد.</p>
<p>&nbsp;</p>
<p>دانلود درایور&nbsp;AtherosL1cEthernet.kext : <em><strong><a href="https://github.com/OneArtist/Legacy-Hackintosh/blob/main/Kext-Files/AtherosL1cEthernet.kext.zip">کلیک کنید</a></strong></em></p>
<p>&nbsp;</p>
<p>جداول ACPI</p>
<p>با توجه به اینکه پردازنده&zwnj;ی انتخابی یعنی Intel Pentium G850 در نسخه&zwnj;های جدید macOS پشتیبانی نمی&zwnj;شود&nbsp;باید ویرایش&zwnj;هایی در جداول ACPI مادربرد برای افزودن سازگاری به سیستم&zwnj;عامل انجام شود تا سیستم&zwnj;عامل بتواند با این پردازنده بوت شود و به خوبی کار کند.</p>
<p>&nbsp;</p>
<p>دانلود :&nbsp;<em><strong><a class="js-navigation-open Link--primary" title="SSDT-CPU.aml" href="https://github.com/OneArtist/Legacy-Hackintosh/blob/main/ACPI%20Patches/SSDT-CPU.aml" data-pjax="#repo-content-pjax-container">SSDT-CPU.aml</a></strong></em></p>
<p>دانلود :&nbsp;<em><strong><a class="js-navigation-open Link--primary" title="SSDT-EC.aml" href="https://github.com/OneArtist/Legacy-Hackintosh/blob/main/ACPI%20Patches/SSDT-EC.aml" data-pjax="#repo-content-pjax-container">SSDT-EC.aml</a></strong></em></p>
<p>دانلود :&nbsp;<em><strong><a class="js-navigation-open Link--primary" title="SSDT-PMC.aml" href="https://github.com/OneArtist/Legacy-Hackintosh/blob/main/ACPI%20Patches/SSDT-PMC.aml" data-pjax="#repo-content-pjax-container">SSDT-PMC.aml</a></strong></em></p>
<p>&nbsp;</p>
<p>درایورهای مورد نیاز</p>
<p>در بوت&zwnj;لودر Clover نسخه&zwnj;ی 5138 باید درایورهای سازگار با این نسخه استفاده شوند، لذا می&zwnj;توانید آنها را در ادامه از همین صفحه دانلود کنید و نیازی به استفاده از درایورهای نسخه&zwnj;ی 4988 ندارید.</p>
<p>&nbsp;</p>
<p>درایورهای عمومی و پایه : <em><strong><a href="https://github.com/OneArtist/Legacy-Hackintosh/blob/main/Drivers-5138/Base%20Drivers.zip">دانلود</a></strong></em>&nbsp;-&gt; استفاده از این درایورها الزامی است.</p>
<p>درایورهای فایل سیستم : <em><strong><a href="https://github.com/OneArtist/Legacy-Hackintosh/blob/main/Drivers-5138/FileSystem%20Drivers.zip">دانلود</a></strong></em>&nbsp;-&gt; استفاده از این درایورها الزامی است.</p>
<p>درایورهای موس و کیبرد : <em><strong><a href="https://github.com/OneArtist/Legacy-Hackintosh/blob/main/Drivers-5138/Mouse%20and%20Keyboard%20Drivers.zip">دانلود</a></strong></em>&nbsp;-&gt; استفاده از این درایورها اختیاری است.</p>
<p>درایور&nbsp;CsmVideoDxe.efi : <em><strong><a href="https://github.com/OneArtist/Legacy-Hackintosh/blob/main/Drivers-5138/CsmVideoDxe.efi.zip">دانلود</a></strong></em>&nbsp;-&gt; استفاده از این درایور اختیاری است.</p>
<p>درایور&nbsp;EmuVariableUefi.efi : <em><strong><a href="https://github.com/OneArtist/Legacy-Hackintosh/blob/main/Drivers-5138/EmuVariableUefi.efi.zip">دانلود</a></strong></em>&nbsp;-&gt; استفاده از این درایور برای گرافیک&zwnj;های انویدیا الزامی است.</p>
<p>درایور&nbsp;OpenRuntime.efi : <em><strong><a href="https://github.com/OneArtist/Legacy-Hackintosh/blob/main/Drivers-5138/OpenRuntime.efi.zip">دانلود</a></strong></em> -&gt; این درایور مربوط به مدیریت رم می&zwnj;باشد و استفاده از آن الزامی است.</p>
<p>درایور&nbsp;PartitionDxe.efi : <em><strong><a href="https://github.com/OneArtist/Legacy-Hackintosh/blob/main/Drivers-5138/PartitionDxe.efi.zip">دانلود</a></strong></em> -&gt; استفاده از این درایور اختیاری است.</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
</div>