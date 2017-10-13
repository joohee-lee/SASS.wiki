# Sass output style

##  scss 파일을 css 파일로 변환 시켜줄 명령 

~~~~        
sass 작성한scss_파일명.scss 변환될_css파일명.css
ex) sass base.scss base.css
~~~~


## Sass supports four different output styles.
* :nested
* :compact
* :expanded
* :compressed

~~~
.widget-social {
    text-align: right;

    a,
    a:visited {
        padding: 0 3px;
        color: #222222;
        color: rgba(34, 34, 34, 0.77);
     }

    a:hover {
        color: #B00909;
    }

}
~~~

###  :nested

sass --watch style.scss:style.css --style nested
~~~ 
.widget-social {
  text-align: right; }
  .widget-social a,
  .widget-social a:visited {
    padding: 0 3px;
    color: #222222;
    color: rgba(34, 34, 34, 0.77); }
  .widget-social a:hover {
    color: #B00909; }
~~~ 

###  :expanded

* sass --watch style.scss:style.css --style expanded
~~~
.widget-social {
  text-align: right;
}
.widget-social a,
.widget-social a:visited {
  padding: 0 3px;
  color: #222222;
  color: rgba(34, 34, 34, 0.77);
}
.widget-social a:hover {
  color: #B00909;
}

~~~


###  :compact
* sass --watch style.scss:style.css --style compact
~~~
.widget-social { text-align: right; }
.widget-social a, .widget-social a:visited { padding: 0 3px; color: #222222; color: rgba(34, 34, 34, 0.77); }
.widget-social a:hover { color: #B00909; }
~~~    

### :compressed
* sass --watch style.scss:style.css --style compressed
~~~ 
.widget-social{text-align:right}.widget-social a,.widget-social a:visited{padding:0 3px;color:#222222;color:rgba(34,34,34,0.77)}.widget-social a:hover{color:#B00909}
~~~  