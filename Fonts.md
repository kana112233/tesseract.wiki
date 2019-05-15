#Tesseract培训的字体


Tesseract培训可以使用由文本制作的图像,这些图像是使用字体列表呈现的.
这些字体必须在运行培训过程的主机上可用.


用于训练3.05的OCR引擎和4.0.0中的传统OCR引擎的字体在[training/language-specific.sh]中定义(https://github.com/tesseract-ocr/tesseract/blob/主/SRC/训练/language-specific.sh).


[langdata/font_properties](https://github.com/tesseract-ocr/langdata/blob/master/font_properties)中列出了更多字体.
如果将字体添加到第一个文件(或通过命令行参数显式指定),则必须将它们添加到第二个文件中.


用于在4.0.0中训练LSTM OCR引擎的字体在[langdata_lstm repo](https://github.com/tesseract-ocr/langdata_lstm)中的`<lang>/okfonts.txt`文件中定义.


##查找字体


要查找系统上已安装的将呈现给定培训文本的字体,您可以使用以下命令(更改语言代码和目录位置以匹配您的设置). 
fontslist.txt将提供可在`training/language-specific.sh`中使用的文本.


```
text2image --find_fonts \
--fonts_dir /usr/share/fonts \
--text ./langdata/eng/eng.training_text \
--min_coverage .9  \
--outputbase ./langdata/eng/eng \
|& grep raw \
 | sed -e 's/ :.*/@ \\/g' \
 | sed -e "s/^/  '/" \
 | sed -e "s/@/'/g" >./langdata/eng/fontslist.txt
```
The above will not work for Fraktur fonts, it will identify all Latin fonts also. Review the generated images and choose appropriate fonts.

##字体安装


### Debian


在Debian GNU Linux和类似的发行版(Linux Mint,Ubuntu,...),

可以像这样安装所需的字体:


#AMHARIC_FONTS(todo)
    
#ANCIENT_GREEK_FONTS(待办事项)
    
#ARABIC_FONTS(todo)
    
#ARMENIAN_FONTS(todo)
    
#BENGALI_FONTS(todo)
    
#BURMESE_FONTS(todo)
    
#CHI_SIM_FONTS(todo)
    
#CHI_TRA_FONTS(todo)


#DEVANAGARI_FONTS(另见下面的外部链接)
    
apt-get install fonts-deva


#EARLY_LATIN_FONTS(待办事项)
    
#FRAKTUR_FONTS(todo)
    
#GEORGIAN_FONTS(todo)
    
#GREEK_FONTS(todo)
    
#GUJARATI_FONTS(todo)
    
#HEBREW_FONTS(todo)


#JPN_FONTS(todo)
    
apt-get install fonts-noto-cjk fonts-japanese-mincho.ttf fonts-takao-gothic fonts-vlgothic


#KANNADA_FONTS(todo)
    
#KHMER_FONTS(todo)
    
#KOREAN_FONTS(todo)
    
#KURDISH_FONTS(todo)
    
#KYRGYZ_FONTS(todo)
    
#LAOTHIAN_FONTS(todo)


#LATIN_FONTS
    
apt-get install fonts-dejavu gsfonts ttf-mscorefonts-installer


#MALAYALAM_FONTS(todo)


#NEOLATIN_FONTS(仍然不完整)
    
apt-get install fonts-ebgaramond fonts-gfs-didot fonts-gfs-didot-classic fonts-junicode


#NORTH_AMERICAN_ABORIGINAL_FONTS(todo)
    
#OLD_GEORGIAN_FONTS(todo)
    
#ORIYA_FONTS(todo)
    
#PERSIAN_FONTS(todo)
    
#PUNJABI_FONTS(todo)
    
#RUSSIAN_FONTS(todo)
    
#SINHALA_FONTS(todo)
    
#SYRIAC_FONTS(todo)
    
#TAMIL_FONTS(todo)
    
#TELUGU_FONTS(todo)
    
#THAANA_FONTS(todo)
    
#THAI_FONTS(todo)
    
#TIBETAN_FONTS(todo)
    
#VERTICAL_FONTS(todo)
    
#VIETNAMESE_FONTS(todo)


已安装的字体由命令`fc-list`显示.
另请参阅[Debian wiki](https://wiki.debian.org/Fonts).


`text2image --fonts_dir/usr/share/fonts --list_available_fonts`也会显示所有字体.


##链接


###(大多数免费)字体的来源


####拉丁字体


* https://fontlibrary.org/en(GFS Bodoni)

* https://fonts.google.com/
* http://iginomarini.com/fell/the-revival-fonts/
* http://scholarsfonts.net/(Cardo)

* http://scripts.sil.org/cms/scripts/page.php?site_id=nrsi&id=FontDownloads(SILFonts)

* http://www.ctan.org/tex-archive/fonts(GFS Bodoni)

* http://www.steffmann.de/wordpress/test-2/

####梵文字体


* [Aksharayogini2](http://aksharyogini.sudhanwa.com/download/Aksharyogini2Normal.ttf)

* [AksharayoginiBoldItalic](http://aksharyogini.sudhanwa.com/download/AksharyoginiBoldItalic.ttf)

* [AksharayoginiBold](http://aksharyogini.sudhanwa.com/download/AksharyoginiBold.ttf)

* [AksharayoginiItalic](http://aksharyogini.sudhanwa.com/download/AksharyoginiItalic.ttf)

* [Aksharayogini](http://aksharyogini.sudhanwa.com/download/AksharyoginiNormal.ttf)

* [Ananda Akchyar Devanagari](http://www.deviantart.com/download/528435924/ananda_akchyar_devanagari_unicode_by_lalitkala-d8qm7ro.zip?token=93007db762db7368ba4846c0de5b4e5f3dfdadd8&ts=1501873924)

* [AnnapurnaSIL](http://software.sil.org/downloads/d/annapurna/AnnapurnaSIL-1.201.zip)

* [CDAC-Surekh Bold](http://biharvidhanparishad.gov.in/Fonts/CDACSRBT.TTF)

* [CDAC-Surekh Normal](http://biharvidhanparishad.gov.in/Fonts/CDACSRNT.TTF)

* [CDAC-Yogesh Bold](http://biharvidhanparishad.gov.in/Fonts/CDACOTYGB.TTF)

* [CDAC-Yogesh Italic](http://biharvidhanparishad.gov.in/Fonts/CDACYGIT.TTF)

* [CDAC-Yogesh Normal](http://biharvidhanparishad.gov.in/Fonts/CDACOTYGN.TTF)

* [Chandas](http://www.sanskritweb.net/cakram/chandas.ttf)

* [Gotu](https://ektype.in/gotu.html)

* [Jaini](https://ektype.in/jaini-1096.html)

* [Jaini Purva](https://ektype.in/jaini-1096.html)

* [Lohit Devanagari](https://releases.pagure.org/lohit/Lohit-Devanagari.ttf)

* [Nakula](http://bombay.indology.info/software/fonts/devanagari/nakula.ttf)

* [Mukta](https://ektype.in/mukta.html)

* [Murty Hindi](http://www.murtylibrary.com/mcli-fonts.php)

* [Murty Sanskrit](http://www.murtylibrary.com/mcli-fonts.php)

* [Sahadeva](http://bombay.indology.info/software/fonts/devanagari/sahadeva.ttf)

* [Sanskrit2003](http://www.sanskritweb.net/itrans/sanskrit2003.zip)

* [Santipur OT](http://www.sanskritweb.net/itrans/santipurot.zip)

* [Sharad76](http://www.setuadvertising.com/sharad76/)

* [Shobhika](https://github.com/Sandhi-IITBombay/Shobhika/releases/)

* [Shree-DV0726-OT](http://biharvidhanparishad.gov.in/Fonts/SHREE-DV0726-OT.TTF)

* [Siddhanta](https://sites.google.com/site/bayaryn/siddhanta-variations.zip?attredirects=0)

* [Uttara](http://www.sanskritweb.net/cakram/uttara.ttf)

* [Yashomudra字体](https://github.com/RajyaMarathiVikasSanstha/Yashomudra/tree/master/TTF%20Files)

* [Google Devanagari字体](https://fonts.google.com/?subset=devanagari)

* [来自TDIL Hindi CD的字体](http://ildc.in/Hindi/GIST/hindi_cd_2/windows/index.htm)

* [来自Bihar Vidhan Parishad](http://biharvidhanparishad.gov.in/HindiFonts.htm)

* [链接自bih.nic.in](http://industries.bih.nic.in/HindiFonts.htm)


#### Fraktur字体


* http://unifraktur.sourceforge.net/maguntia.html(UnifrakturMaguntia)

* http://www.orbitals.com/self/ligature/ligature.htm(Vyld)

* https://www.fontyukle.net/de/1,Walbaum

* http://de.ffonts.net/Walbaum-Fraktur.font.download

* http://www.1001fonts.com/fraktur-fonts.html

* http://www.dafont.com/fette-unz-fraktur.font

* http://www.1001freefonts.com/fette_fraktur.font

* http://www.ligafaktur.de/Schriften.html

* http://www.morscher.com/3r/fonts/fraktur.htm


####希伯来语字体

* [Open Siddur项目中的希伯来字体列表](http://opensiddur.org/tools/fonts/)


####字体集合


* http://www.abstractfonts.com/
* http://www.schriftarten-fonts.de/(德语)


###有关字体的更多信息


* https://en.wikipedia.org/wiki/Fraktur

* http://www.orbitals.com/self/ligature/ligature.htm 18世纪的连字和字体

* http://www.steffmann.de/wordpress/(德语)


