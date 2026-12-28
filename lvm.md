# 🍰 یادگیری LVM به زبان مراسم کیک‌خوری!

اگر از توضیح‌های خشک و کتابی خسته شدی، کل داستان **LVM** توی لینوکس دقیقاً شبیه یه مهمونی کیک‌خوریه 🎉

---

## 🗺️ کل ماجرا در یک نگاه

📦 **دیسک خام** (`/dev/sdb`) ← کیکِ توی جعبه
⬇️
🏷️ **PV** (`pvcreate`) ← زدن برچسب شناسنامه روی کیک
⬇️
🪑 **VG** (`vgcreate`) ← چیدن کیک‌ها روی میز و بُرش زدن به تکه‌های ۴ مگابایتی
⬇️
🍽️ **LV** (`lvcreate`) ← کشیدن کیک توی بشقابِ هر مهمون
⬇️
🍴 **Filesystem** (`mkfs.ext4`) ← گذاشتن قاشق و چنگال کنار بشقاب
⬇️
📂 **Mount** (`mount`) ← آوردن بشقاب سرِ سفره!

---

## 🪜 ۶ قدمِ ساده از قنادی تا سرِ سفره

### ۱. خریدن کیک‌ها 📦
دیسک‌های جدید رو وصل می‌کنیم و اسمشون رو می‌بینیم:
```bash
lsblk
```

### ۲. زدن برچسب شناسنامه (`PV`) 🏷️
یه مُهر و کد یکتا (UUID) روی دیسک می‌زنیم تا LVM بشناسدش:
```bash
sudo pvcreate /dev/sdb /dev/sdc
```

### ۳. چیدن روی میز (`VG`) 🪑
کیک‌ها رو می‌چینیم روی یه میز اختصاصی (مثلاً میز آمیش‌های هلندی 😄 یا میز ایتالیایی‌ها 🇮🇹).
> 💡 **قانون میزها:** هر بشقاب فقط از روی میزِ خودش می‌تونه کیک برداره!

```bash
sudo vgcreate vg_amish /dev/sdb /dev/sdc
```

### ۴. کشیدن توی بشقاب (`LV`) 🍽️
یه تیکه ۵۰۰ مگابایتی از روی میز می‌ذاریم توی بشقابِ اول:
```bash
sudo lvcreate -L 500M -n plate1 vg_amish
```

### ۵. گذاشتن قاشق و چنگال (`Filesystem`) 🍴
بشقاب رو با `ext4` آمادهٔ خوردن می‌کنیم:
```bash
sudo mkfs.ext4 /dev/vg_amish/plate1
```

### ۶. آوردن سرِ سفره (`Mount`) 📂
بشقاب رو وصل می‌کنیم به یه پوشه تا بتونیم توش فایل بریزیم:
```bash
sudo mkdir -p /mnt/cake
sudo mount /dev/vg_amish/plate1 /mnt/cake
```

---

## 🎉 وسطِ مهمونی چه کارهایی می‌شه کرد؟

### ➕ مهمون بازم کیک می‌خواد! (بزرگ کردن آنلاین)
بدون اینکه بشقاب رو از جلوش برداری، بقیهٔ فضای آزادِ میز رو می‌ریزی توش:
```bash
# اگر روی میز کیک تموم شد، اول یه کیک جدید بیار:
sudo pvcreate /dev/sdd
sudo vgextend vg_amish /dev/sdd

# اضافه کردن فضا به بشقاب (فلگ -r فایل‌سیستم رو هم همزمان بزرگ می‌کنه):
sudo lvextend -r -l +100%FREE /dev/vg_amish/plate1
```

### 🔄 سینیِ کیک ترک برداشت! (جابه‌جایی زندهٔ دیسک)
یه دیسک جدید میاری روی میز، برش‌ها رو زنده منتقل می‌کنی روش و دیسک خراب رو برمی‌داری:
```bash
sudo pvcreate /dev/sde
sudo vgextend vg_amish /dev/sde
sudo pvmove /dev/sdb /dev/sde
sudo vgreduce vg_amish /dev/sdb
sudo pvremove /dev/sdb
```

### ➖ رژیم لاغری! (کوچک کردن — فقط `ext4`)
> ⚠️ حتماً قبلش `umount` کن و فلگ `-r` یادت نره!

```bash
sudo umount /mnt/cake
sudo e2fsck -f /dev/vg_amish/plate1
sudo lvreduce -r -L -200M /dev/vg_amish/plate1
sudo mount /dev/vg_amish/plate1 /mnt/cake
```

### ⏳ ماشین زمان! (Snapshot)
قبل از خرابکاری عکس می‌گیری؛ اگر گند زدی برش می‌گردونی:
```bash
# گرفتن اسنپ‌شات:
sudo lvcreate -s -L 100M -n snap_cake /dev/vg_amish/plate1

# برگشت به عقب:
sudo umount /mnt/cake
sudo lvconvert --merge /dev/vg_amish/snap_cake
sudo mount /dev/vg_amish/plate1 /mnt/cake
```

---

## 👀 دستورهای دید زدنِ اوضاع

```bash
sudo pvs   # 🏷️ وضعیت کیک‌ها (PV)
sudo vgs   # 🪑 وضعیت میزها و فضای خالی (VG)
sudo lvs   # 🍽️ وضعیت بشقاب‌ها (LV)
```
