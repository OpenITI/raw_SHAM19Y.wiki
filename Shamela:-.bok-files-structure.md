Shamela bok files are downloadable as zipped folders in the RAR format from all book pages on its website.

![Shamela bok file thumbnail](https://shamela.ws/files/img/front/bok.png)

Bok files are in fact mdb database files and can be opened in MS Access, or accessed with an odbc ([Open DataBase Connectivity](https://nl.wikipedia.org/wiki/Open_DataBase_Connectivity)) driver (e.g., [pypyodbc](https://pypi.org/project/pypyodbc/) for Python). 

The files contain the following tables and columns: 

* Main: contains the metadata of the file
    * betaka : 

        a long string containing the main metadata about the book (different categories are separated by linebreaks; heading of category separated from data by a colon and a space (“: ”). 

        NB: not always all categories are present. 

        Categories:


        *  الكتاب : title
        * المؤلف : author
        * المحقق : editor
        * الناشر : publisher
        * الطبعة : date and number (in Arabic ordinal numbers, e.g., الثانية) of the edition
        * عدد الأجزاء : number of volumes
        * رسالة : Info on the type of dissertation if the work is a dissertation
        * إعداد : Author (if the work is a dissertation)
        * إشراف : Supervisor (if the book is a dissertation)
        * العام الجامعي : Academic year (if the work is a dissertation)
        * [ترقيم الكتاب موافق للمطبوع] : digitization checked; page numbers follow the print version etc.
        * [الكتاب مرقم آليا غير موافق للمطبوع] : Automatically digitized; page numbers etc. do not follow a specific print version

    * bk : book title
    * auth : short version of the author’s name
    * lng : long version of the author’s name
    * authinf : longer information on the author
    * higrid : Hijri date of the author’s death (date, or sometimes “معاصر”, if author is still alive)
    * ad : AD/CE date of the author’s death (e.g., 855; 99999 if “muʿāṣir”, contemporary)
    * cat : genre
    * bkid : Shamela book ID
    * aseal : ? (e.g., 08BF59FA)
    * blnk : ? (e.g., None)
    * bver : ? (e.g., 1)
    * inf : ? (e.g., None)
    * islamshort : ? (e.g., 0)
    * oauth : Shamela author ID?? (e.g., 71)
    * oauthver : ? (e.g., 5)
    * onum : Shamela book ID (onum = old number?)
    * over : ? (e.g., 1)
    * pdf : ? pdf is available? (e.g., 1, None)
    * pdfcs : ? (e.g., 1)
    * seal : ? (e.g., FFC9D645)
    * shrtcs : ? (e.g., 0)
    * tafseernam : ? (e.g., None)
    * vername : ? (e.g., None)

* bxxxx (where xxxx is the Shamela id number of the book): contains the text
	* id : id of the section
	* page : the page number
	* part : the volume number
	* nass : the text of the page
	* b1  
	* hno  
	* aya  
	* sora 
	* seal 
	* na 
* txxxx (where xxxx is the Shamela id number of the book): contains the headings of each section
	* id : id of the section (see also bxxxx)
	* lvl : level of the section (1 = highest)
	* sub : 
	* tit : title of the section
* nBound
	* bcode 
	* dver 
	* d 
	* b 
	* bver 
* abc
	* a 
	* b 
	* c 
* men_b
	* name 
	* id 
	* manid 
	* bk 
* men_h
	* name 
	* id 
	* upg 
* men_u
	* name 
	* id 
	* bk 
* com
	* id 
	* com 
	* bk 
* oShrooh
	* sharh 
	* matn 
	* sharhver 
	* matnver 
* Shrooh
	* sharh
	* matn
	* matnid
	* sharhid 
* oShr
	* sharh 
	* matn 
	* matnid 
	* sharhid 
* Shorts
	* ramz 
	* bk 
	* nass 
* avPdf
	* onum
	* def
	* cs
	* vername
	* pdfver
* sPdf
	* onum 
	* part 
	* sfilename