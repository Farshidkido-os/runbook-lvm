```


در حقیقت مثل برگزاری یه مراسم شیرینی با حضور از مردم مختلف مسیحی سر تا سر دنیاست 


sudo pvs                                # وضعیت دیسک‌های فیزیکی و فضای خالی هرکدام

 
یک : امضا برای اینکه این دیسک برای ال وی ام هستش 
دو : اختصاص یک یو یو ایدی بهش 
سوم : ایجاد فضا برای متا دیتا 

حالا اگر ننویسیم چه مشکلی رو به وجود میاره 
میتونی با 
fdisk 
ساده بری جلو و مونت کنی و کار رو ادامه بدی اما خب مشکلش اینه که 


sudo vgs                                # وضعیت استخرها و کل فضای آزاد (VFree)
sudo lvs -a -o +devices,segtype         # کالبدشکافی پارتیشن‌ها، نوع چیدمان و دیسک‌های زیرین
```
```
sudo pvcreate /dev/sdb /dev/sdc                         # آماده‌سازی دیسک‌های خام
sudo vgcreate vg_storage /dev/sdb /dev/sdc              # ساخت استخر
sudo lvcreate -L 10G -n lv_data vg_storage              # ساخت پارتیشن خطی (Linear)
sudo lvcreate -i 2 -I 64 -L 10G -n lv_fast vg_storage   # ساخت پارتیشن نواری (Striped)
sudo lvcreate -m 1 -L 10G -n lv_safe vg_storage         # ساخت پارتیشن آینه‌ای (Mirrored / RAID1)
sudo mkfs.ext4 /dev/vg_storage/lv_data                  # فرمت کردن
```
```
sudo lvextend -r -L +5G /dev/vg_storage/lv_data       # اضافه کردن ۵ گیگ
sudo lvextend -r -l +100%FREE /dev/vg_storage/lv_data # مصرف کل فضای خالی استخر
```
```
sudo umount /mnt/data
sudo e2fsck -f /dev/vg_storage/lv_data
sudo lvreduce -r -L 5G /dev/vg_storage/lv_data
sudo mount /dev/vg_storage/lv_data /mnt/data
```
```
sudo pvmove /dev/sdc                    # تخلیه‌ی زنده داده‌های دیسک روی بقیه‌ی دیسک‌های گروه
sudo vgreduce vg_old /dev/sdc           # جدا کردن دیسک خالی از گروه اول
sudo vgextend vg_new /dev/sdc           # اضافه کردن دیسک به گروه دوم
```
```
sudo lvcreate -s -L 500M -n snap_data /dev/vg_storage/lv_data   # گرفتن اسنپ‌شات قبل از تغییر
# --- انجام تغییرات یا خرابکاری ---
```
```
sudo umount /mnt/data                                           # جدا کردن پارتیشن برای بازگشت فوری
sudo lvconvert --merge /dev/vg_storage/snap_data                # بازگرداندن به لحظه اسنپ‌شات
sudo mount /dev/vg_storage/lv_data /mnt/data                    # مانت دوباره
```
