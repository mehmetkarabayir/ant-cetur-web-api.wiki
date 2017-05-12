# Antsoft - Çetur Logo Entegrasyonu

## Giriş

Uygulamamız Web Api servis aracılığıyla Logo Aktarım Arayüzüne onaylanmak üzere veri girişinin sağlanmasını sağlar. 

### Uygulama Web Adresi:  henüz belirsiz

## Güvenlik

Uygulama Basic-Authentication mantığı ile çalışmaktadır. Metotlara "Authorization" parametresi olarak size verilecek olan sabit veriyi girmeniz durumunda ilgili metodu kullanabiliyor olacaksınız.

## Uygulama Metodları

Uygulama da 3 adet metot bulunmaktadır.

### 1- CheckApi()
"GET" metodu ile çalışır. Uygulamanın alive "çalışıyor" olduğunun bilgisini geri döner. Herhangi bir ekstra işlemi yoktur.

### 2- CreateInvoice(Invoice invoice)
Uygulama arayüzüne aktarılacak olan Satın Alma Faturaları işlemlerinin oluşturulmasında kullanılır. Invoice sınıfı türünden veri bekler. Uygulamayı çağıran taraftan gelecek content-type bilgisine bağlı olarak XML ve JSON geri dönüşler yapabilir, aynı şekilde bu tiplerde gönderilen verileri kabul edebilir. Örnekleri JSON olarak veriyor olacağız.

### Invoice Sınıfı
<b>Date</b> : İşlem tarih bilgisi. (Ör: 2017-05-04)<br>
<b>ArpCode</b> : Cari kod bilgisi. (Ör: 120.01.058)<br>
<b>Description</b> : Fatura açıklaması bilgisi. (Ör: Virman)<br>
<b>Currency</b> : İşlem döviz türü bilgisi (Ör: TRY, EUR, USD)<br>
<b>InvoiceLines</b> : Fatura işlemlerinin detay bilgilerinin tutulduğu jenerik liste türüdür. İçerisinde birden fazla veri olabilir.<br><br>

<b>InvoiceLines Sınıfı</b><br>
<b>Type</b> : İşlem türü. (Hizmet, Stok)<br>
<b>MasterCode</b> : İşlem kodu (Hizmet kodu, Stok kodu) - (String)<br>
<b>Quantity</b> : Adet - (String)<br>
<b>Price</b> : Birim fiyat. - (String)<br>


## Uygulama Örnekleri

### CheckApi()

<b>Headers</b><br>
Host: http://localhost:81/api/Logo/CheckApi<br>
Content-Type: application/json<br>
Authorization: Basic YW50c29mdA==<br><br>

<b>Result</b><br>
status: 200 OK<br>
Pragma: no-cache<br>
Date: Thu, 04 May 2017 16:31:34 GMT<br>
Server: Microsoft-IIS/8.5<br>
X-AspNet-Version: 4.0.30319<br>
X-Powered-By: ASP.NET<br>
Content-Type: application/json; charset=utf-8<br>
Cache-Control: no-cache<br>
Content-Length: 42<br>
Expires: -1<br>

{"Code":1,"Message":"Success","FicheNo":0}<br>
<br><br>
### CreateInvoice(Invoice invoice)

<b>Headers</b><br>
Host: http://localhost:81/api/Logo/CreateInvoice<br>
Content-Type: application/json<br>
Authorization: Basic YW50c29mdA==<br><br>

<b>Body</b><br>
{<br>
	"Date": "2017-05-09",<br>
	"ArpCode": "120.01.058",<br>
        "Currency": "TRY",<br>
	"Description": "Alınan hizmet bedeli",<br>
	"InvoiceLines": [{<br>
		"MasterCode": "A1",<br>
		"Quantity": 1,<br>
		"Price": 84.74,<br>
	}]<br>
}

<b>Response</b><br>
status: 200 OK<br>
Pragma: no-cache<br>
Date: Wed, 10 May 2017 11:39:24 GMT<br>
Server: Microsoft-IIS/10.0<br>
X-AspNet-Version: 4.0.30319<br>
X-Powered-By: ASP.NET<br>
Content-Type: application/json; charset=utf-8<br>
Cache-Control: no-cache<br>
X-SourceFiles: =?UTF-8?B?QzpcVXNlcnNcTUVITUVUXERvY3VtZW50c1xWaXN1YWwgU3R1ZGlvIDIwMTJcUHJvamVjdHNcSHVya3VzXEh1cmt1c0ZpbmFuc1dlYkFwaVxIdXJrdXNGaW5hbnNXZWJBcGlcYXBpXExvZ29cQ3JlYXRlSGF2YWxlRWZ0?= <br>
Content-Length: 43<br>
Expires: -1<br>
<br>
{"Code":1,"Message":"Success","FicheNo":20}<br>