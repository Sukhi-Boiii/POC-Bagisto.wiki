Researchers: Sukhwinder Singh & Venkatesh L Sharma

https://demo.bagisto.com is hosted latest version (2.3.8) of Bagisto application - for demo purposes. 
 
To reproduce the issue:
 
1. navigate to https://demo.bagisto.com
2. click on prepare demo and wait for few seconds
3. now click on navigate to Admin Panel on top right corner
4. credentials will be filled by default, click on sign in
5. now go to settings -> locales 
6. click on create locale
7. scroll down to description and give valid code, name and directon. 
8. now click on add Image icon and go to upload functionality
9. now upload a .svg/jpg (SVG in my case) extension file containing following xss payload (xss.svg/jpg):
 
<?xml version="1.0" standalone="no"?>
<!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN" "http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd">
 
<svg version="1.1" baseProfile="full" xmlns="http://www.w3.org/2000/svg">
   <polygon id="triangle" points="0,0 0,50 50,0" fill="#009900" stroke="#004400"/>
   <script type="text/javascript">
      alert(document.domain);
   </script>
</svg>
 
10. click on save and go to edit the same locale, right click on the logo file uploaded and click on inspect.
11. now you can find the url for the file in insepct elelement, copy paste the url in a new broswer tab, the uploaded xss file will be executed on demo.bagisto.com