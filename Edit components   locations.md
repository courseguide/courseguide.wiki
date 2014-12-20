* Edit search result view :  
/home/cpcoursegude/public_html/joomla123/components/com_rssearch/views/results/tmpl/default.php :  

```
<?php if ($this->type && isset($result->type)) { ?>
			<div class="rssearch_type">
				<!--(<?php echo $result->type; ?>)--> COMMENT THIS OUT TO REMOVE "Joomla article" tag
			</div>
			<?php } ?>
```  
and also edit the content of "all results" list : 
```
<div class="rssearch_content">
				<?php echo substr_replace(substr_replace($this->HighlightSearch($this->search, $this->cutText($result->text, $this->nr_words)), "", 0, 27), "", -15, 15); ?> </div>
```


* Edit contact form :  
/home/cpcoursegude/public_html/joomla123/templates/baseline/html/com_contact/contact  

* Graph components / modules :  
/home/cpcoursegude/public_html/joomla123/components/com_freevotes/  
/home/cpcoursegude/public_html/joomla123/moduless/mod_freevotes/  

* edit search bar :   
/var/www/html/joomla123/modules/mod_rssearch/tmpl/default.php  

* remove the images from the menu buttons :  
/var/www/html/joomla123/templates/baseline/html/mod_menu/yjsgmega/yjsg_modhelper.php

