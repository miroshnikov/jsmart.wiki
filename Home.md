#jSmart - JavaScript template engine

 * [Getting Started](GettingStarted)
 * [Syntax](syntax)
 * [Variable modifiers](modifiers)
  * [capitalize capitalize]
  * [cat cat]
  * [count count]
  * [count_characters count_characters]
  * [count_paragraphs count_paragraphs]
  * [count_sentences count_sentences]
  * [count_words count_words]
  * [date_format date_format]
  * [default default]
  * [escape escape]
  * [indent indent]
  * [lower lower]
  * [nl2br nl2br]
  * [regex_replace regex_replace]
  * [replace replace]
  * [spacify spacify]
  * [string_format string_format]
  * [strip strip]
  * [strip_tags strip_tags]
  * [truncate truncate]
  * [upper upper]
  * [wordwrap wordwrap]
 * [Structures_and_functions Built-in Statements and Functions]
  * [append {append}]
  * [assign {assign}]
  * [block {block}]
  * [break {break}]
  * [call {call}]
  * [config_load {config_load}]
  * [continue {continue}]
  * [debug {debug}]
  * [capture {capture}]
  * [eval {eval}]
  * [extends {extends}]
  * [for {for} {forelse}]
  * [foreach {foreach} {foreachelse}]
    * [foreach#@key @key]
    * [foreach#@index @index]
    * [foreach#@iteration @iteration]
    * [foreach#@first @first]
    * [foreach#@last @last]
    * [foreach#@show @show]
    * [foreach#@total @total]
    * [break {break}]
    * [continue {continue}]
  * [function {function}]
  * [javascript {javascript}]
  * [if {if},{elseif},{else}]
  * [include {include}]
  * [include_javascript {include_javascript}]
  * [include_php {include_php}]
  * [insert {insert}]
  * [rldelim {ldelim},{rdelim}]
  * [literal {literal}]
  * [nocache {nocache}]
  * [php {php}]
  * [section {section} {sectionelse}]
    * .index
    * .index_prev
    * .index_next
    * .iteration
    * .first
    * .last
    * .rownum
    * .loop
    * .show
    * .total 
    * [break {break}]
    * [continue {continue}]
  * [strip {strip}]
  * [while {while}]
 * Plugins
  * [counter {counter}]
  * [cycle {cycle}]
  * [eval {eval}]
  * [fetch_plugin {fetch}]
  * [html_checkboxes {html_checkboxes}]
  * [html_image {html_image}]
  * [html_options {html_options}]
  * [html_radios {html_radios}]
  * [html_select_date {html_select_date}]
  * [html_select_time {html_select_time}]
  * [html_table {html_table}]
  * [mailto {mailto}]
  * [math {math}]
  * [textformat {textformat}]
 * API
   * [ctor jSmart constructor]
   * [fetch fetch] - returns the template output
   * [registerPlugin prototype.registerPlugin] - dynamically register plugins
   * [escape_html escape_html]
   * [addDefaultModifier addDefaultModifier]
   * [registerFilter registerFilter]
   * [configLoad configLoad]
   * [clearConfig clearConfig]
   * [getConfig prototype.getConfig] - returns config text
   * [getTemplate prototype.getTemplate] - returns template text
   * [getFile prototype.getFile] - return file's text
   * [getJavascript prototype.getJavascript] - return JavaScript code
   * [auto_literal prototype.auto_literal]
   * [debugging jSmart.prototype.debugging]
   * [left_right_delimiter prototype.left_delimiter, prototype.right_delimiter]
 * [CreatePlugin Extending jSmart With Plugins]
   * [CreatePlugin#Function_plugin Function]
   * [CreatePlugin#Block_plugin Block]
   * [CreatePlugin#Variable_Modifier_plugin Modifier]
 * [IncludeTemplates How to include one template in another]
 * [Template_inheritance Template inheritance (extending) and overriding]
 * [caching Caching]
 * [Smarty_template_in_javascript How to use Smarty template in Javascript]
 * [load_templates_from_separate_files How to load templates from separate external files]