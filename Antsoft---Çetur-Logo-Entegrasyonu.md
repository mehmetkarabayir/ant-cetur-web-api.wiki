# Antsoft - Çetur Logo Entegrasyonu

## Giriş

Uygulamamız Web Api servis aracılığıyla Logo Aktarım Arayüzüne onaylanmak üzere veri girişinin sağlanmasını sağlar. 

### Uygulama Web Adresi:  henüz belirsiz

## Güvenlik

Uygulama Basic-Authentication mantığı ile çalışmaktadır. Metotlara "Authorization" parametresi olarak size verilecek olan sabit veriyi girmeniz durumunda ilgili metodu kullanabiliyor olacaksınız.

## Uygulama Metodları

Uygulama da 3 adet metot bulunmaktadır.

### 1- ApiCheck()
"GET" metodu ile çalışır. Uygulamanın alive "çalışıyor" olduğunun bilgisini geri döner. Herhangi bir ekstra işlemi yoktur.

### 2- CreateMaterialSlips(MaterialSlips element)
Uygulama arayüzüne aktarılacak olan Sarf ve Ambar Fişleri işlemlerinin oluşturulmasında kullanılır. MaterialSlips sınıfı türünden veri bekler. Uygulamayı çağıran taraftan gelecek content-type bilgisine bağlı olarak XML ve JSON geri dönüşler yapabilir, aynı şekilde bu tiplerde gönderilen verileri kabul edebilir. Örnekleri JSON olarak veriyor olacağız.

### MaterialSlips Sınıfı
<b>MaterialSlipsType</b> : İşlem tipi bilgisi. (Enum) (Warehouse (Ambar Fişi) = 25, Consumption (Sarf Fişi) = 12)<br>
<b>Date</b> : İşlem tarih bilgisi. (Ör: 2017-05-04)<br>
<b>SourceWarehouse</b> : Kaynak ambar bilgisi. (Ör: 35)<br>
<b>SourceCostGroup</b> : Kaynak maliyet grubu. (Ör: 35)<br>
<b>DestinationWarehouse</b> : Hedef ambar bilgisi. (Ör: 39)<br>
<b>DestinationCostGroup</b> : Hedef maliyet grubu. (Ör: 39)<br>
<b>Currency</b> : Döviz türü bilgisi (Ör: TRY, USD, EUR)<br>
<b>LstMaterialSlipsTransactions</b> : Sarf ve Ambar Fişi işlemlerinin detay bilgilerinin tutulduğu jenerik liste türüdür. İçerisinde birden fazla veri olabilir. MaterialSlipsTransactions türünde veri tutar.<br><br>

<b>MaterialSlipsTransactions Sınıfı</b><br>
<b>ItemCode</b> : Malzeme Kodu bilgisi. (Hizmet, Stok)<br>
<b>OhpCode1</b> : Masraf Merkezi Kodu (Ör: CHÜMM-015) (String)<br>
<b>Quantity</b> : Adet (Ör: 1) <br>


### 3- CreatePurchaseInvoice(PurchaseInvoice element)
Uygulama arayüzüne aktarılacak olan Satınalma ve Alınan Hizmet Fişleri işlemlerinin oluşturulmasında kullanılır. PurchaseInvoice sınıfı türünden veri bekler. Uygulamayı çağıran taraftan gelecek content-type bilgisine bağlı olarak XML ve JSON geri dönüşler yapabilir, aynı şekilde bu tiplerde gönderilen verileri kabul edebilir. Örnekleri JSON olarak veriyor olacağız.

### PurchaseInvoice Sınıfı
<b>InvoiceType</b> : İşlem tipi bilgisi. (Enum) (Purchase (Satınalma Fişi) = 1, Serve (Hizmet Fişi) = 4)<br>
<b>Date</b> : İşlem tarih bilgisi. (Ör: 2017-05-04)<br>
<b>ArpCode</b> : Cari kodu bilgisi. (Ör: 320.TASIT.018)<br>
<b>OhpCode</b> : Masraf merkezi kodu bilgisi. (Ör: CHÜMM-001)<br>
<b>Description1</b> : Fiş Açıklaması.<br>
<b>PaymentCode</b> : Ödeme kodu bilgisi. (Ör: 30)<br>
<b>Currency</b> : Döviz türü bilgisi. (Ör: TRY, USD, EUR)<br>
<b>LstPurchaseInvoiceTransactions</b> : Satınalma ve Alınan Hizmet Fişi işlemlerinin detay bilgilerinin tutulduğu jenerik liste türüdür. İçerisinde birden fazla veri olabilir. PurchaseInvoiceTransactions türünde veri tutar.<br><br>

<b>PurchaseInvoiceTransactions Sınıfı</b><br>
<b>TransactionType</b> : İşlem Tipi bilgisi. (Purchase (Satınalma Fişi) = 0, Serve (Hizmet Fişi) = 4)<br>
<b>MasterCode</b> : Malzeme Kodu bilgisi. (Ör: CTR-12062-01)<br>
<b>OhpCode1</b> : Masraf Merkezi Kodu bilgisi. (Ör: CHÜMM-015)<br>
<b>Quantity</b> : Adet (Ör: 1) <br>
<b>Price</b> : Birim fiyat bilgisi. (Ör: 243.48)<br>
<b>Description</b> : Satır Açıklaması.<br>

### 4- CreateClCard(LogoClCard element)
Uygulama arayüzüne aktarılacak olan Cari Kart işlemlerinin oluşturulmasında kullanılır. LogoClCard sınıfı türünden veri bekler. Uygulamayı çağıran taraftan gelecek content-type bilgisine bağlı olarak XML ve JSON geri dönüşler yapabilir, aynı şekilde bu tiplerde gönderilen verileri kabul edebilir. Örnekleri JSON olarak veriyor olacağız.

### LogoClCard Sınıfı
<b>Code</b> : Cari kod bilgisi. (Ör: 120.01.001)<br>
<b>Definition</b> : Cari Ünvanı bilgisi. (Ör: Antsoft Bilişim Hizmetleri Ltd. Şti.)<br>
<b>Address</b> : Adres bilgisi. (Ör: Kayışdağı)<br>
<b>TaxNumber</b> : Vergi numarası bilgisi. (Ör: 1234567890)
<b>TaxOffice</b> : Vergi dairesi bilgisi. (Ör: Kozyatağı)

### 4- GetWarehouseList()
LOGO'da tanımlı olan Ambar bilgilerini döner. Uygulamayı çağıran taraftan gelecek content-type bilgisine bağlı olarak XML ve JSON geri dönüşler yapabilir, aynı şekilde bu tiplerde gönderilen verileri kabul edebilir. Örnekleri JSON olarak veriyor olacağız.

## Uygulama Örnekleri

### ApiCheck()

<b>Headers</b><br>
Host: http://localhost:81/api/ApiCheck<br>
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
### CreateMaterialSlips(MaterialSlips element)

<b>Headers</b><br>
Host: http://localhost:81/api/MaterialSlips<br>
Content-Type: application/json<br>
Authorization: Basic YW50c29mdA==<br><br>

<b>Body</b><br>
{<br>
        "MaterialSlipsType" : 25,
	"Date": "2017-05-09",<br>
        "SourceWarehouse": 13,
        "SourceCostGroup": 13,
        "DestinationWarehouse": 39,
        "DestinationCostGroup": 39,
        "Currency": 1,<br>
	"LstMaterialSlipsTransactions": [{<br>
		"ItemCode": "CTR-12070-01",<br>
		"OhpCode1": "CHÜMM-015",<br>
		"Quantity": 1<br>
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

### CreatePurchaseInvoice(PurchaseInvoice element)

<b>Headers</b><br>
Host: http://localhost:81/api/CreatePurchaseInvoice<br>
Content-Type: application/json<br>
Authorization: Basic YW50c29mdA==<br><br>

<b>Body</b><br>
{<br>
        "InvoiceType" : 1,
	"Date": "2017-05-09",<br>
        "ArpCode": "320.TASIT.018",
        "OhpCode": "CHÜMM-001",
        "Description1": "FT:ANS2017000000218 Antsoft Motorlu Araçlar San.Tic.",
        "PaymentCode": 30,
        "Currency": 1,<br>
	"LstPurchaseInvoiceTransactions": [{<br>
		"TransactionType": 0,<br>
                "MasterCode": "CTR-12062-01",<br>
		"OhpCode1": "CHÜMM-015",<br>
		"Quantity": 1<br>,
                "Price": 58.22<br>,
                "Description": "FT:ANS2017000000218 Antsoft Motorlu Araçlar San.Tic.Ltd.Şti"<br>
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



### CreateClCard(LogoClCard element)

<b>Headers</b><br>
Host: http://localhost:81/api/CreateClCard<br>
Content-Type: application/json<br>
Authorization: Basic YW50c29mdA==<br><br>

<b>Body</b><br>
{<br>
"Code": "120.01.001",<br>
"Definition": "Antsoft Bilişim Hizmetleri Ltd. Şti.",<br>
"Address": "Kayışdağı",<br>
"TaxNumber": "1234567890"<br>,
"TaxOffice": "Kozyatağı"<br>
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


### GetWarehouseList()

<b>Headers</b><br>
Host: http://localhost:81/api/GetWarehouseList<br>
Content-Type: application/json<br>
Authorization: Basic YW50c29mdA==<br><br>

<b>Response</b><br>
status: 200 OK<br>
Pragma: no-cache<br>
Date: Fri, 26 May 2017 16:42:59 GMT<br>
Server: Microsoft-IIS/10.0<br>
X-AspNet-Version: 4.0.30319<br>
X-Powered-By: ASP.NET<br>
Content-Type: application/json; charset=utf-8<br>
Cache-Control: no-cache<br>
X-SourceFiles: =?UTF-8?B?QzpcVXNlcnNcTUVITUVUXERvY3VtZW50c1xWaXN1YWwgU3R1ZGlvIDIwMTJcUHJvamVjdHNcQ2V0dXJXZWJBcGlcQ2V0dXJXZWJBcGlcYXBpXEdldFdhcmVob3VzZUxpc3Q=?=<br>
Content-Length: 120<br>
Expires: -1<br>

[{"LogicalRef":39,"WarehouseId":0,"WarehouseName":"Gebze"},{"LogicalRef":42,"WarehouseId":10,"WarehouseName":"Bilecik"}]