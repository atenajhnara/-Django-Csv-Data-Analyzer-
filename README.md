# 📊 Django CSV Data Analyzer | تحلیلگر داده CSV با جنگو

یک وب اپلیکیشن کوچک جنگو که به کاربران اجازه می‌دهد فایل‌های CSV خود را آپلود کنند و به سرعت نمودار و تحلیل آماری ساده از داده‌ها دریافت کنند.  
کاربر می‌تواند ستون‌های عددی را مشاهده کند و نمودار خطی بین دو ستون عددی را ببیند.

A small Django web app that allows users to upload CSV files and quickly get charts and basic statistical analysis.  
Users can view numeric columns and generate a simple line chart between two numeric columns.

---

## 🧠 Features | قابلیت‌ها

- آپلود فایل CSV و تشخیص خودکار encoding  
- ارائه خلاصه آماری (mean, std, min, max و …)  
- نمودار خطی بین دو ستون عددی با Plotly  
- مدیریت خطا در صورت عدم وجود داده‌های عددی کافی  
- رابط کاربری ساده با دکمه آپلود و نمایش نتیجه  

---

## ⚙️ How It Works | نحوه کار

1. کاربر فایل CSV را آپلود می‌کند.  
2. برنامه encoding فایل را تشخیص می‌دهد و با pandas می‌خواند.  
3. اگر فایل حداقل دو ستون عددی داشته باشد:  
    - خلاصه آماری تولید می‌شود  
    - نمودار خطی با plotly ایجاد می‌شود  
4. نتیجه و نمودار در همان صفحه نمایش داده می‌شوند.  

Steps:  
1. User uploads a CSV file.  
2. The app auto-detects the file encoding and reads it with pandas.  
3. If the file has at least two numeric columns:  
    - A statistical summary is generated  
    - A line chart is created with Plotly  
4. The summary and chart are displayed on the page.

---

## 🧩 Key Code Structure | ساختار اصلی کد

```python
# models.py
class DataFile(models.Model):
    file = models.FileField(upload_to='uploads/')
    uploaded_at = models.DateTimeField(auto_now_add=True)

# forms.py
class DataFileForm(forms.ModelForm):
    class Meta:
        model = DataFile
        fields = ('file',)

# views.py
def upload_file(request):
    chart = None
    stats = None
    if request.method == 'POST':
        form = DataFileForm(request.POST, request.FILES)
        if form.is_valid():
            datafile = form.save()
            df = pd.read_csv(datafile.file.path, engine='python')
            numeric_cols = df.select_dtypes(include=['number']).columns
            if len(numeric_cols) >= 2:
                chart = px.line(df, x=numeric_cols[0], y=numeric_cols[1]).to_html(full_html=False)
            stats = df.describe().to_html()