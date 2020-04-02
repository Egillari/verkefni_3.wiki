1. [tinkercad skrá](https://www.tinkercad.com/things/jxcf0e92GFB-master-and-slave/editel)
1. 
1. 
* Hvað er átt við með samstilltum (e. synchronous) samskiptastaðli? : þá eru báðir aðlar með sæmu klukku t.d ef þú setur delay(50); í báða kóðana þá mun delayið gerast á sama tíma (ef það er á sama stað í kóðanum)
* Hver er munurinn á SDA og SCL?
     * SDA : er rásin þar sem ardurinoinn sendir upplisingar á milli sín
     * SCL : er rásin þar sem klukkan er sem bæði ardurino munu nota
* Í Master kóðanum er línan Wire.begin(); og í Slave kóðanum er sambærileg lína Wire.begin(8);.
Hvað þýðir talan 8 í Slave kóðanum? : Talan 8 er slave address
Hvað þýðir að það er engin tala í Master kóðanum? : þá viljum við að sá ardurino sé master