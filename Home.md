# jade-php experiment

**_This project is now closing, because of my modification became too large, I'm moving the result of this to new project([jade4php](https://github.com/kurohara/jade4php), [grunt-jade-mod](https://github.com/kurohara/grunt-jade-mod), [jade-mod-cli](https://github.com/kurohara/jade-mod-cli)), please refer to there if interested in._**

***

this repository(https://github.com/kurohara/jade-php) is a fork of well known jade-php project(https://github.com/viniwrubleski/jade-php).  
I'm working for this just for my website construction, so if jade and jade-php become inconvenient for my site, I may quit working for this repository.

Currently, this is in experiment state, so may change frequently.

## bug(?) fix

* First, I tried to use jade-php with using grunt-jade-php, then I found I can not use 'include' feature with relative path, so I gave up to use grunt-jade-php.
  After that, I've made grunt-contrib-jade usable with jade-php.  
  (see [here](https://github.com/kurohara/grunt-contrib-jade/wiki) for about the modification)  

* After I made grunt-contrib-jade usable with jade-php, I found jade-php drops all attributes from html tags, because the modification I made to grunt-contrib-jade was making conjunction jade-php with latest version of jade, it made internal interface mismmatch.
  I decided to modify jade-php itself to support only latest version of jade(1.9.2).

## new feature
* Php often uses the format of  

        <tagname <?php get_attribute_string(); ?>>
  but jade(and of cource so is jade-php) only support the form of   

        tagname(attributename=value)

  , you need to specify "attributename=", so the style of  

        tagname("<?php get_attribute_string() ?>")
  is invalid, only  

        tagname(attributename="<?php get_attribute_value(); ?>")
  format was acceptable.

  I thought if the first style can be produceable, it may be very convenient, so I added "pseudo attribute" feature like:  

        tagname(__pairstrip1="<?php get_attribute_string(); ?>")
  produces:  

        <tagname <?php get_attribute_string(); ?>>

  the pseudo attribute name "__pairstrip1" can have any number at its tailing, so "__pairstrip100" is also valid.  
  (and "__pairstrip" is also).  
  You need to set 'usestrip' option to true in Gruntfile to use this pseudo attribute name feature.  

  (I think the name "__pairstrip" is too long, I'm looking for alternative idea just now)  

* <?php echo ...?> , I don't need 'echo'.  

        tagname(attr!=some_php_function())

  produces:  

        <tagname attr="<?php echo some_php_function();?>">

  if you don't need 'echo', you can specify prefix '-'.

        tagname(attr!=-some_php_function())

  produces:

        <tagname attr="<?php some_php_function();?>">

  
## how to use
If you use the build system other than Grunt, I'm sorry but this is not for you.
#### installation

___Please install 'jade-php' and 'grunt-contrib-jade' from github, not from npm repository.___  

1. Install my fork of jade-php and grunt-contrib-jade into your working directory from github.  
   If your working directory looks like,   

        +-your_working_directory
            |
            +- Gruntfile.js
            |
            +- your files and directories for your site.
            |
            +- node_modules

   you can install my fork of jade-php from github by doing, 

        npm install [--save-dev] kurohara/jade-php

   and as same as for grunt-contrib-jade,    

        npm install [--save-dev] kurohara/grunt-contrib-jade

   Additionally, you need to install jade on top of your working directory.  

        npm install [--save-dev] jade

#### Gruntfile
Gruntfile.js sample  

        module.exports = function(grunt) {
          var path = require('path');
          grunt.initConfig({
            pkg: grunt.file.readJSON('package.json'),
            jade: {
              compile: {
                options: {
                  modifiers: [ 'jade-php' ],  // setting this option make 'jade-php' attached to jade language.
                  usestrip: true, // setting this to true makes '__pairstrip*' attributes usable.
                  client: false,
                  pretty: true,
                  basedir: path.join(path.resolve('.'), 'jade/')
                },
                files: [ {
                  expand: true,
                  cwd: path.join(path.resolve('.'), 'jade/'),
                  src: ['*.jade'],
                  dest: path.resolve('.'),
                  ext: '.php',
                } ]
              }
            },
          });
        
          grunt.loadNpmTasks('grunt-contrib-jade');
        
        }

## samples
### * simple - 1
   ./jade/sample1.jade  

        html(language='en')
          body
            - foreach ($this->list as $list):
              li!= $list
                div(list!=$list)
            - endforeach
            div(pair="test")
              | testtest
            div("test")
              | testtest
            div(_pair=$test)
              | testtest
            div(class=$test)
              | testtest

   ./sample1.php  

        <html language="en">
          <body>
            <?php foreach ($this->list as $list): ?>
            <li>
              <div list="<?php echo $list; ?>"></div></li>
            <?php endforeach ?>
            <div pair="test">testtest</div>
            <div test="test">testtest</div>
            <div _pair="<?php echo htmlspecialchars($test, ENT_QUOTES, 'UTF-8'); ?>">testtest </div>
            <div class="<?php echo htmlspecialchars($test, ENT_QUOTES, 'UTF-8'); ?>">testtest </div>
          </body>
        </html>

### * simple - 2
   ./jade/sample2.jade  

        html(__pairstrip1="<?php language_attributes(); ?>")
          body
            // marker for splitter tool

   ./sample2.php  

        <html <?php language_attributes(); ?> >
          <body>
            <!-- marker for splitter tool-->
          </body>
        </html>

### * include and mixin
   ./jade/inc/mixin.jade  

        mixin phtml(attr)
          <html <?php language_attributes(); ?>>
        
        mixin pbody(attr)
          <body <?php body_class(); ?>>
        
        mixin chtml()
          </html>
        
        mixin cbody()
          </body>

   ./jade/sample3.jade  

        include inc/mixin.jade
        
        doctype html
        +phtml
        +pbody
        - foreach ($this->list as $list):
          li
            != $list
            div(__list!=$list)
        - endforeach
        +cbody
        +chtml

   ./sample3.php  

        <!DOCTYPE html><html <?php language_attributes(); ?>><body <?php body_class(); ?>>
        <?php foreach ($this->list as $list): ?>
        <li>
          <?php echo $list; ?>
          <div __list="<?php echo $list; ?>"></div>
        </li>
        <?php endforeach ?></body></html>

### * may be able to be used with Wordpress

   ./headerfooter.jade  

        doctype
        html(__pairstrip!=-language_attributes(), class="no-js")
          head
            meta(charset!=-bloginfo('charset'))
            meta(name="viewport", content="width=device-width")
            link(rel="pingback", href!=-bloginfo( 'pingback_url'))
            // test if IE9
            <!--[if lt IE 9]>
            script(src!="<?php echo esc_url( get_template_directory_uri() );?>/js/html5.js")
            // end of test
            <![endif]-->
            script function(){document.documentElement.className='js'})();
            title
              - wp_title('|', true, 'right')
            - wp_head()
          body
            div
              // marker for splitter tool.
            div

   ./headerfooter.php  

        <!DOCTYPE html>
        <html <?php language_attributes(); ?>  class="no-js">
          <head>
            <meta charset="<?php bloginfo('charset'); ?>">
            <meta name="viewport" content="width=device-width">
            <link rel="pingback" href="<?php bloginfo( 'pingback_url'); ?>">
            <!-- test if IE9--><!--[if lt IE 9]>
            <script src="<?php echo esc_url( get_template_directory_uri() );?>/js/html5.js"></script>
            <!-- end of test--><![endif]-->
            <script>function(){document.documentElement.className='js'})();</script>
            <title>
              <?php wp_title('|', true, 'right') ?>
            </title>
            <?php wp_head() ?>
          </head>
          <body>
            <div>
              <!-- marker for splitter tool.-->
            </div>
            <div></div>
          </body>
        </html>

## bugs and problems
* When using jade-php with grunt-contrib-jade, there is no way to check the version mismatch.