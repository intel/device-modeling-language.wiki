<!--
  © 2024 Intel Corporation
  SPDX-License-Identifier: MPL-2.0
-->
<dl>
<dt><i>dml</i> &rarr;</dt>
<dd>
 <i> maybe_provisional </i> <i> maybe_device </i> <i> maybe_bitorder </i> <i> device_statements </i> </dd>
<dt><i>maybe_provisional</i> &rarr;</dt>
<dd>
 <code>provisional</code> <i> ident_list </i> <code>;</code> <br/><b>|</b> &lt;empty&gt; </dd>
<dt><i>maybe_device</i> &rarr;</dt>
<dd>
 <code>device</code> <i> objident </i> <code>;</code> <br/><b>|</b> &lt;empty&gt; </dd>
<dt><i>maybe_bitorder</i> &rarr;</dt>
<dd>
 &lt;empty&gt; <br/><b>|</b> <code>bitorder</code> <i> ident </i> <code>;</code> </dd>
<dt><i>device_statements</i> &rarr;</dt>
<dd>
 <i> device_statements </i> <i> device_statement </i> <br/><b>|</b> &lt;empty&gt; </dd>
<dt><i>device_statement</i> &rarr;</dt>
<dd>
 <i> toplevel </i> <br/><b>|</b> <i> object </i> <br/><b>|</b> <i> toplevel_param </i> <br/><b>|</b> <i> method </i> <br/><b>|</b> <i> bad_shared_method </i> <br/><b>|</b> <i> istemplate </i> <code>;</code> <br/><b>|</b> <i> toplevel_if </i> <br/><b>|</b> <i> error_stmt </i> <br/><b>|</b> <i> in_each </i> </dd>
<dt><i>toplevel_param</i> &rarr;</dt>
<dd>
 <i> param </i> </dd>
<dt><i>toplevel_if</i> &rarr;</dt>
<dd>
 <i> hashif </i> <code>(</code> <i> expression </i> <code>)</code> <code>{</code> <i> device_statements </i> <code>}</code> <i> toplevel_else </i> </dd>
<dt><i>toplevel_else</i> &rarr;</dt>
<dd>
 &lt;empty&gt; <br/><b>|</b> <i> hashelse </i> <code>{</code> <i> device_statements </i> <code>}</code> <br/><b>|</b> <i> hashelse </i> <i> toplevel_if </i> </dd>
<dt><i>array_list</i> &rarr;</dt>
<dd>
 &lt;empty&gt; <br/><b>|</b> <i> array_list </i> <code>[</code> <i> arraydef </i> <code>]</code> </dd>
<dt><i>object</i> &rarr;</dt>
<dd>
 <i> maybe_extension </i> <code>register</code> <i> objident </i> <i> array_list </i> <i> sizespec </i> <i> offsetspec </i> <i> maybe_istemplate </i> <i> object_spec </i> </dd>
<dt><i>bitrangespec</i> &rarr;</dt>
<dd>
 <code>@</code> <i> bitrange </i> <br/><b>|</b> &lt;empty&gt; </dd>
<dt><i>object</i> &rarr;</dt>
<dd>
 <i> maybe_extension </i> <code>field</code> <i> objident </i> <i> array_list </i> <i> bitrangespec </i> <i> maybe_istemplate </i> <i> object_spec </i> </dd>
<dt><i>bitrange</i> &rarr;</dt>
<dd>
 <code>[</code> <i> expression </i> <code>]</code> <br/><b>|</b> <code>[</code> <i> expression </i> <code>:</code> <i> expression </i> <code>]</code> </dd>
<dt><i>session</i> &rarr;</dt>
<dd>
 <code>session</code> </dd>
<dt><i>object</i> &rarr;</dt>
<dd>
 <i> session_decl </i> </dd>
<dt><i>session_decl</i> &rarr;</dt>
<dd>
 <i> session </i> <i> named_cdecl </i> <code>;</code> <br/><b>|</b> <i> session </i> <i> named_cdecl </i> <code>=</code> <i> initializer </i> <code>;</code> <br/><b>|</b> <i> session </i> <code>(</code> <i> cdecl_maybe_discarded_list_nonempty </i> <code>)</code> <code>;</code> <br/><b>|</b> <i> session </i> <code>(</code> <i> cdecl_maybe_discarded_list_nonempty </i> <code>)</code> <code>=</code> <i> initializer </i> <code>;</code> </dd>
<dt><i>object</i> &rarr;</dt>
<dd>
 <i> saved_decl </i> </dd>
<dt><i>saved_decl</i> &rarr;</dt>
<dd>
 <code>saved</code> <i> named_cdecl </i> <code>;</code> <br/><b>|</b> <code>saved</code> <i> named_cdecl </i> <code>=</code> <i> initializer </i> <code>;</code> <br/><b>|</b> <code>saved</code> <code>(</code> <i> cdecl_maybe_discarded_list_nonempty </i> <code>)</code> <code>;</code> <br/><b>|</b> <code>saved</code> <code>(</code> <i> cdecl_maybe_discarded_list_nonempty </i> <code>)</code> <code>=</code> <i> initializer </i> <code>;</code> </dd>
<dt><i>object</i> &rarr;</dt>
<dd>
 <i> maybe_extension </i> <code>connect</code> <i> objident </i> <i> array_list </i> <i> maybe_istemplate </i> <i> object_spec </i> <br/><b>|</b> <i> maybe_extension </i> <code>interface</code> <i> objident </i> <i> array_list </i> <i> maybe_istemplate </i> <i> object_spec </i> <br/><b>|</b> <i> maybe_extension </i> <code>attribute</code> <i> objident </i> <i> array_list </i> <i> maybe_istemplate </i> <i> object_spec </i> <br/><b>|</b> <i> maybe_extension </i> <code>bank</code> <i> objident </i> <i> array_list </i> <i> maybe_istemplate </i> <i> object_spec </i> <br/><b>|</b> <i> maybe_extension </i> <code>event</code> <i> objident </i> <i> array_list </i> <i> maybe_istemplate </i> <i> object_spec </i> <br/><b>|</b> <i> maybe_extension </i> <code>group</code> <i> objident </i> <i> array_list </i> <i> maybe_istemplate </i> <i> object_spec </i> <br/><b>|</b> <i> maybe_extension </i> <code>port</code> <i> objident </i> <i> array_list </i> <i> maybe_istemplate </i> <i> object_spec </i> <br/><b>|</b> <i> maybe_extension </i> <code>implement</code> <i> objident </i> <i> array_list </i> <i> maybe_istemplate </i> <i> object_spec </i> <br/><b>|</b> <i> maybe_extension </i> <code>subdevice</code> <i> objident </i> <i> array_list </i> <i> maybe_istemplate </i> <i> object_spec </i> </dd>
<dt><i>maybe_default</i> &rarr;</dt>
<dd>
 <code>default</code> <br/><b>|</b> &lt;empty&gt; </dd>
<dt><i>maybe_colon</i> &rarr;</dt>
<dd>
 <code>:</code> <br/><b>|</b> &lt;empty&gt; </dd>
<dt><i>method</i> &rarr;</dt>
<dd>
 <i> method_qualifiers </i> <code>method</code> <i> objident </i> <i> method_params_typed </i> <i> maybe_colon </i> <i> maybe_default </i> <i> compound_statement </i> <br/><b>|</b> <i> method_qualifiers </i> <code>method</code> <i> objident </i> <i> method_params_typed </i> <code>;</code> <br/><b>|</b> <code>inline</code> <code>method</code> <i> objident </i> <i> method_params_maybe_untyped </i> <i> maybe_colon </i> <i> maybe_default </i> <i> compound_statement </i> </dd>
<dt><i>arraydef</i> &rarr;</dt>
<dd>
 <i> ident_or_discard </i> <code>&lt;</code> <i> expression </i> <br/><b>|</b> <i> ident_or_discard </i> <code>&lt;</code> <code>...</code> </dd>
<dt><i>template_stmts</i> &rarr;</dt>
<dd>
 &lt;empty&gt; <br/><b>|</b> <i> template_stmts </i> <i> template_stmt </i> </dd>
<dt><i>template_stmt</i> &rarr;</dt>
<dd>
 <i> object_statement_or_typedparam </i> <br/><b>|</b> <code>shared</code> <i> method_qualifiers </i> <code>method</code> <i> shared_method </i> <br/><b>|</b> <code>shared</code> <i> hook_decl </i> </dd>
<dt><i>method_qualifiers</i> &rarr;</dt>
<dd>
 &lt;empty&gt; <br/><b>|</b> <code>independent</code> <br/><b>|</b> <code>independent</code> <code>startup</code> <br/><b>|</b> <code>independent</code> <code>startup</code> <code>memoized</code> </dd>
<dt><i>shared_method</i> &rarr;</dt>
<dd>
 <i> ident </i> <i> method_params_typed </i> <code>;</code> <br/><b>|</b> <i> ident </i> <i> method_params_typed </i> <i> maybe_colon </i> <code>default</code> <i> compound_statement </i> <br/><b>|</b> <i> ident </i> <i> method_params_typed </i> <i> maybe_colon </i> <i> compound_statement </i> </dd>
<dt><i>toplevel</i> &rarr;</dt>
<dd>
 <code>template</code> <i> objident </i> <i> maybe_istemplate </i> <code>{</code> <i> template_stmts </i> <code>}</code> <br/><b>|</b> <code>header</code> <code>%{ ... %}</code> <br/><b>|</b> <code>footer</code> <code>%{ ... %}</code> <br/><b>|</b> <code>_header</code> <code>%{ ... %}</code> <br/><b>|</b> <code>loggroup</code> <i> ident </i> <code>;</code> <br/><b>|</b> <code>constant</code> <i> ident </i> <code>=</code> <i> expression </i> <code>;</code> <br/><b>|</b> <code>extern</code> <i> named_cdecl </i> <code>;</code> <br/><b>|</b> <code>typedef</code> <i> named_cdecl </i> <code>;</code> <br/><b>|</b> <code>extern</code> <code>typedef</code> <i> named_cdecl </i> <code>;</code> <br/><b>|</b> <code>import</code> <i> utf8_sconst </i> <code>;</code> </dd>
<dt><i>object_desc</i> &rarr;</dt>
<dd>
 <i> composed_string_literal </i> <br/><b>|</b> &lt;empty&gt; </dd>
<dt><i>maybe_extension</i> &rarr;</dt>
<dd>
 <code>in</code> <br/><b>|</b> &lt;empty&gt; </dd>
<dt><i>object_spec</i> &rarr;</dt>
<dd>
 <i> object_desc </i> <code>;</code> <br/><b>|</b> <i> object_desc </i> <code>{</code> <i> object_statements </i> <code>}</code> </dd>
<dt><i>object_statements</i> &rarr;</dt>
<dd>
 <i> object_statements </i> <i> object_statement </i> <br/><b>|</b> &lt;empty&gt; </dd>
<dt><i>object_statement</i> &rarr;</dt>
<dd>
 <i> object_statement_or_typedparam </i> <br/><b>|</b> <i> bad_shared_method </i> </dd>
<dt><i>bad_shared_method</i> &rarr;</dt>
<dd>
 <code>shared</code> <i> method_qualifiers </i> <code>method</code> <i> shared_method </i> </dd>
<dt><i>toplevel</i> &rarr;</dt>
<dd>
 <code>export</code> <i> expression </i> <code>as</code> <i> expression </i> <code>;</code> </dd>
<dt><i>object_statement_or_typedparam</i> &rarr;</dt>
<dd>
 <i> object </i> <br/><b>|</b> <i> param </i> <br/><b>|</b> <i> method </i> <br/><b>|</b> <i> istemplate </i> <code>;</code> <br/><b>|</b> <i> object_if </i> <br/><b>|</b> <i> error_stmt </i> <br/><b>|</b> <i> in_each </i> </dd>
<dt><i>in_each</i> &rarr;</dt>
<dd>
 <code>in</code> <code>each</code> <i> istemplate_list </i> <code>{</code> <i> object_statements </i> <code>}</code> </dd>
<dt><i>hashif</i> &rarr;</dt>
<dd>
 <code>#if</code> <br/><b>|</b> <code>if</code> </dd>
<dt><i>hashelse</i> &rarr;</dt>
<dd>
 <code>#else</code> <br/><b>|</b> <code>else</code> </dd>
<dt><i>object_if</i> &rarr;</dt>
<dd>
 <i> hashif </i> <code>(</code> <i> expression </i> <code>)</code> <code>{</code> <i> object_statements </i> <code>}</code> <i> object_else </i> </dd>
<dt><i>object_else</i> &rarr;</dt>
<dd>
 &lt;empty&gt; <br/><b>|</b> <i> hashelse </i> <code>{</code> <i> object_statements </i> <code>}</code> <br/><b>|</b> <i> hashelse </i> <i> object_if </i> </dd>
<dt><i>param</i> &rarr;</dt>
<dd>
 <code>param</code> <i> objident </i> <i> paramspec_maybe_empty </i> <br/><b>|</b> <code>param</code> <i> objident </i> <code>auto</code> <code>;</code> <br/><b>|</b> <code>param</code> <i> objident </i> <code>:</code> <i> paramspec </i> <br/><b>|</b> <code>param</code> <i> objident </i> <code>:</code> <i> ctypedecl </i> <i> paramspec_maybe_empty </i> </dd>
<dt><i>paramspec_maybe_empty</i> &rarr;</dt>
<dd>
 <i> paramspec </i> <br/><b>|</b> <code>;</code> </dd>
<dt><i>paramspec</i> &rarr;</dt>
<dd>
 <code>=</code> <i> expression </i> <code>;</code> <br/><b>|</b> <code>default</code> <i> expression </i> <code>;</code> </dd>
<dt><i>method_outparams</i> &rarr;</dt>
<dd>
 &lt;empty&gt; <br/><b>|</b> <code>-&gt;</code> <code>(</code> <i> cdecl_maybe_discarded_list </i> <code>)</code> </dd>
<dt><i>method_params_maybe_untyped</i> &rarr;</dt>
<dd>
 <code>(</code> <i> cdecl_maybe_discarded_or_ident_list </i> <code>)</code> <i> method_outparams </i> <i> throws </i> </dd>
<dt><i>method_params_typed</i> &rarr;</dt>
<dd>
 <code>(</code> <i> cdecl_maybe_discarded_list </i> <code>)</code> <i> method_outparams </i> <i> throws </i> </dd>
<dt><i>throws</i> &rarr;</dt>
<dd>
 <code>throws</code> <br/><b>|</b> &lt;empty&gt; </dd>
<dt><i>maybe_istemplate</i> &rarr;</dt>
<dd>
 &lt;empty&gt; <br/><b>|</b> <i> istemplate </i> </dd>
<dt><i>istemplate</i> &rarr;</dt>
<dd>
 <code>is</code> <i> istemplate_list </i> </dd>
<dt><i>istemplate_list</i> &rarr;</dt>
<dd>
 <i> objident </i> <br/><b>|</b> <code>(</code> <i> objident_list </i> <code>)</code> </dd>
<dt><i>sizespec</i> &rarr;</dt>
<dd>
 <code>size</code> <i> expression </i> <br/><b>|</b> &lt;empty&gt; </dd>
<dt><i>offsetspec</i> &rarr;</dt>
<dd>
 <code>@</code> <i> expression </i> <br/><b>|</b> &lt;empty&gt; </dd>
<dt><i>cdecl_maybe_discarded_or_ident</i> &rarr;</dt>
<dd>
 <i> named_cdecl_maybe_discarded </i> <br/><b>|</b> <code>inline</code> <i> ident </i> </dd>
<dt><i>named_cdecl_maybe_discarded</i> &rarr;</dt>
<dd>
 <i> cdecl_maybe_discarded </i> </dd>
<dt><i>named_cdecl</i> &rarr;</dt>
<dd>
 <i> named_cdecl_maybe_discarded </i> </dd>
<dt><i>cdecl_maybe_discarded</i> &rarr;</dt>
<dd>
 <i> basetype </i> <i> cdecl2 </i> <br/><b>|</b> <code>const</code> <i> basetype </i> <i> cdecl2 </i> </dd>
<dt><i>basetype</i> &rarr;</dt>
<dd>
 <i> typeident </i> <br/><b>|</b> <i> struct </i> <br/><b>|</b> <i> layout </i> <br/><b>|</b> <i> bitfields </i> <br/><b>|</b> <i> typeof </i> <br/><b>|</b> <code>sequence</code> <code>(</code> <i> typeident </i> <code>)</code> <br/><b>|</b> <code>hook</code> <code>(</code> <i> cdecl_maybe_discarded_list </i> <code>)</code> </dd>
<dt><i>cdecl2</i> &rarr;</dt>
<dd>
 <i> cdecl3 </i> <br/><b>|</b> <code>const</code> <i> cdecl2 </i> <br/><b>|</b> <code>*</code> <i> cdecl2 </i> <br/><b>|</b> <code>vect</code> <i> cdecl2 </i> </dd>
<dt><i>cdecl3</i> &rarr;</dt>
<dd>
 <i> ident_or_discard </i> <br/><b>|</b> &lt;empty&gt; <br/><b>|</b> <i> cdecl3 </i> <code>[</code> <i> expression </i> <code>]</code> <br/><b>|</b> <i> cdecl3 </i> <code>(</code> <i> cdecl_maybe_discarded_list_opt_ellipsis </i> <code>)</code> <br/><b>|</b> <code>(</code> <i> cdecl2 </i> <code>)</code> </dd>
<dt><i>cdecl_maybe_discarded_list</i> &rarr;</dt>
<dd>
 &lt;empty&gt; <br/><b>|</b> <i> cdecl_maybe_discarded_list_nonempty </i> </dd>
<dt><i>cdecl_maybe_discarded_list_nonempty</i> &rarr;</dt>
<dd>
 <i> cdecl_maybe_discarded </i> <br/><b>|</b> <i> cdecl_maybe_discarded_list_nonempty </i> <code>,</code> <i> cdecl_maybe_discarded </i> </dd>
<dt><i>cdecl_maybe_discarded_list_opt_ellipsis</i> &rarr;</dt>
<dd>
 <i> cdecl_maybe_discarded_list </i> <br/><b>|</b> <code>...</code> <br/><b>|</b> <i> cdecl_maybe_discarded_list_nonempty </i> <code>,</code> <code>...</code> </dd>
<dt><i>cdecl_maybe_discarded_or_ident_list</i> &rarr;</dt>
<dd>
 &lt;empty&gt; <br/><b>|</b> <i> cdecl_maybe_discarded_or_ident_list2 </i> </dd>
<dt><i>cdecl_maybe_discarded_or_ident_list2</i> &rarr;</dt>
<dd>
 <i> cdecl_maybe_discarded_or_ident </i> <br/><b>|</b> <i> cdecl_maybe_discarded_or_ident_list2 </i> <code>,</code> <i> cdecl_maybe_discarded_or_ident </i> </dd>
<dt><i>typeof</i> &rarr;</dt>
<dd>
 <code>typeof</code> <i> expression </i> </dd>
<dt><i>struct</i> &rarr;</dt>
<dd>
 <code>struct</code> <code>{</code> <i> struct_decls </i> <code>}</code> </dd>
<dt><i>struct_decls</i> &rarr;</dt>
<dd>
 <i> struct_decls </i> <i> named_cdecl </i> <code>;</code> <br/><b>|</b> &lt;empty&gt; </dd>
<dt><i>layout_decl</i> &rarr;</dt>
<dd>
 <code>layout</code> <i> utf8_sconst </i> <code>{</code> <i> layout_decls </i> <code>}</code> </dd>
<dt><i>layout</i> &rarr;</dt>
<dd>
 <i> layout_decl </i> </dd>
<dt><i>layout_decls</i> &rarr;</dt>
<dd>
 <i> layout_decls </i> <i> named_cdecl_maybe_discarded </i> <code>;</code> <br/><b>|</b> &lt;empty&gt; </dd>
<dt><i>bitfields</i> &rarr;</dt>
<dd>
 <code>bitfields</code> <i>integer-literal</i> <code>{</code> <i> bitfields_decls </i> <code>}</code> </dd>
<dt><i>bitfields_decls</i> &rarr;</dt>
<dd>
 <i> bitfields_decls </i> <i> named_cdecl </i> <code>@</code> <code>[</code> <i> bitfield_range </i> <code>]</code> <code>;</code> </dd>
<dt><i>bitfield_range</i> &rarr;</dt>
<dd>
 <i> expression </i> <br/><b>|</b> <i> expression </i> <code>:</code> <i> expression </i> </dd>
<dt><i>bitfields_decls</i> &rarr;</dt>
<dd>
 &lt;empty&gt; </dd>
<dt><i>ctypedecl</i> &rarr;</dt>
<dd>
 <i> const_opt </i> <i> basetype </i> <i> ctypedecl_ptr </i> </dd>
<dt><i>ctypedecl_ptr</i> &rarr;</dt>
<dd>
 <i> stars </i> <i> ctypedecl_array </i> </dd>
<dt><i>stars</i> &rarr;</dt>
<dd>
 &lt;empty&gt; <br/><b>|</b> <code>*</code> <code>const</code> <i> stars </i> <br/><b>|</b> <code>*</code> <i> stars </i> </dd>
<dt><i>ctypedecl_array</i> &rarr;</dt>
<dd>
 <i> ctypedecl_simple </i> </dd>
<dt><i>ctypedecl_simple</i> &rarr;</dt>
<dd>
 <code>(</code> <i> ctypedecl_ptr </i> <code>)</code> <br/><b>|</b> &lt;empty&gt; </dd>
<dt><i>const_opt</i> &rarr;</dt>
<dd>
 <code>const</code> <br/><b>|</b> &lt;empty&gt; </dd>
<dt><i>typeident</i> &rarr;</dt>
<dd>
 <i> ident </i> <br/><b>|</b> <code>char</code> <br/><b>|</b> <code>double</code> <br/><b>|</b> <code>float</code> <br/><b>|</b> <code>int</code> <br/><b>|</b> <code>long</code> <br/><b>|</b> <code>short</code> <br/><b>|</b> <code>signed</code> <br/><b>|</b> <code>unsigned</code> <br/><b>|</b> <code>void</code> <br/><b>|</b> <code>register</code> </dd>
<dt><i>assignop</i> &rarr;</dt>
<dd>
 <i> expression </i> <code>+=</code> <i> expression </i> <br/><b>|</b> <i> expression </i> <code>-=</code> <i> expression </i> <br/><b>|</b> <i> expression </i> <code>*=</code> <i> expression </i> <br/><b>|</b> <i> expression </i> <code>/=</code> <i> expression </i> <br/><b>|</b> <i> expression </i> <code>%=</code> <i> expression </i> <br/><b>|</b> <i> expression </i> <code>|=</code> <i> expression </i> <br/><b>|</b> <i> expression </i> <code>&amp;=</code> <i> expression </i> <br/><b>|</b> <i> expression </i> <code>^=</code> <i> expression </i> <br/><b>|</b> <i> expression </i> <code>&lt;&lt;=</code> <i> expression </i> <br/><b>|</b> <i> expression </i> <code>&gt;&gt;=</code> <i> expression </i> </dd>
<dt><i>expression</i> &rarr;</dt>
<dd>
 <i> expression </i> <code>?</code> <i> expression </i> <code>:</code> <i> expression </i> <br/><b>|</b> <i> expression </i> <code>#?</code> <i> expression </i> <code>#:</code> <i> expression </i> <br/><b>|</b> <i> expression </i> <code>+</code> <i> expression </i> <br/><b>|</b> <i> expression </i> <code>-</code> <i> expression </i> <br/><b>|</b> <i> expression </i> <code>*</code> <i> expression </i> <br/><b>|</b> <i> expression </i> <code>/</code> <i> expression </i> <br/><b>|</b> <i> expression </i> <code>%</code> <i> expression </i> <br/><b>|</b> <i> expression </i> <code>&lt;&lt;</code> <i> expression </i> <br/><b>|</b> <i> expression </i> <code>&gt;&gt;</code> <i> expression </i> <br/><b>|</b> <i> expression </i> <code>==</code> <i> expression </i> <br/><b>|</b> <i> expression </i> <code>!=</code> <i> expression </i> <br/><b>|</b> <i> expression </i> <code>&lt;</code> <i> expression </i> <br/><b>|</b> <i> expression </i> <code>&gt;</code> <i> expression </i> <br/><b>|</b> <i> expression </i> <code>&lt;=</code> <i> expression </i> <br/><b>|</b> <i> expression </i> <code>&gt;=</code> <i> expression </i> <br/><b>|</b> <i> expression </i> <code>||</code> <i> expression </i> <br/><b>|</b> <i> expression </i> <code>&amp;&amp;</code> <i> expression </i> <br/><b>|</b> <i> expression </i> <code>|</code> <i> expression </i> <br/><b>|</b> <i> expression </i> <code>^</code> <i> expression </i> <br/><b>|</b> <i> expression </i> <code>&amp;</code> <i> expression </i> <br/><b>|</b> <code>cast</code> <code>(</code> <i> expression </i> <code>,</code> <i> ctypedecl </i> <code>)</code> <br/><b>|</b> <code>sizeof</code> <i> expression </i> <br/><b>|</b> <code>-</code> <i> expression </i> <br/><b>|</b> <code>+</code> <i> expression </i> <br/><b>|</b> <code>!</code> <i> expression </i> <br/><b>|</b> <code>~</code> <i> expression </i> <br/><b>|</b> <code>&amp;</code> <i> expression </i> <br/><b>|</b> <code>*</code> <i> expression </i> <br/><b>|</b> <code>defined</code> <i> expression </i> <br/><b>|</b> <code>stringify</code> <code>(</code> <i> expression </i> <code>)</code> <br/><b>|</b> <code>++</code> <i> expression </i> <br/><b>|</b> <code>--</code> <i> expression </i> <br/><b>|</b> <i> expression </i> <code>++</code> <br/><b>|</b> <i> expression </i> <code>--</code> <br/><b>|</b> <i> expression </i> <code>(</code> <code>)</code> <br/><b>|</b> <i> expression </i> <code>(</code> <i> single_initializer_list </i> <code>)</code> <br/><b>|</b> <i> expression </i> <code>(</code> <i> single_initializer_list </i> <code>,</code> <code>)</code> <br/><b>|</b> <i>integer-literal</i> <br/><b>|</b> <i>hex-literal</i> <br/><b>|</b> <i>binary-literal</i> <br/><b>|</b> <i>char-literal</i> <br/><b>|</b> <i>float-literal</i> <br/><b>|</b> <i>string-literal</i> </dd>
<dt><i>utf8_sconst</i> &rarr;</dt>
<dd>
 <i>string-literal</i> </dd>
<dt><i>expression</i> &rarr;</dt>
<dd>
 <code>undefined</code> <br/><b>|</b> <i> objident_base </i> <br/><b>|</b> <code>default</code> <br/><b>|</b> <i> discard </i> <br/><b>|</b> <code>this</code> <br/><b>|</b> <i> expression </i> <code>.</code> <i> objident_base </i> <br/><b>|</b> <i> expression </i> <code>-&gt;</code> <i> objident_base </i> <br/><b>|</b> <code>sizeoftype</code> <i> typeoparg </i> </dd>
<dt><i>typeoparg</i> &rarr;</dt>
<dd>
 <i> ctypedecl </i> <br/><b>|</b> <code>(</code> <i> ctypedecl </i> <code>)</code> </dd>
<dt><i>expression</i> &rarr;</dt>
<dd>
 <code>new</code> <i> ctypedecl </i> <br/><b>|</b> <code>new</code> <i> ctypedecl </i> <code>[</code> <i> expression </i> <code>]</code> <br/><b>|</b> <code>(</code> <i> expression </i> <code>)</code> <br/><b>|</b> <code>[</code> <i> expression_list </i> <code>]</code> <br/><b>|</b> <i> expression </i> <code>[</code> <i> expression </i> <code>]</code> <br/><b>|</b> <i> expression </i> <code>[</code> <i> expression </i> <code>,</code> <i>identifier</i> <code>]</code> <br/><b>|</b> <i> expression </i> <code>[</code> <i> expression </i> <code>:</code> <i> expression </i> <i> endianflag </i> <code>]</code> <br/><b>|</b> <code>each</code> <i> objident </i> <code>in</code> <code>(</code> <i> expression </i> <code>)</code> </dd>
<dt><i>endianflag</i> &rarr;</dt>
<dd>
 <code>,</code> <i>identifier</i> <br/><b>|</b> &lt;empty&gt; </dd>
<dt><i>expression_opt</i> &rarr;</dt>
<dd>
 <i> expression </i> <br/><b>|</b> &lt;empty&gt; </dd>
<dt><i>expression_list</i> &rarr;</dt>
<dd>
 &lt;empty&gt; <br/><b>|</b> <i> expression </i> <br/><b>|</b> <i> expression </i> <code>,</code> <i> expression_list </i> </dd>
<dt><i>expression_list_ntc_nonempty</i> &rarr;</dt>
<dd>
 <i> expression </i> <br/><b>|</b> <i> expression </i> <code>,</code> <i> expression_list_ntc_nonempty </i> </dd>
<dt><i>composed_string_literal</i> &rarr;</dt>
<dd>
 <i> utf8_sconst </i> <br/><b>|</b> <i> composed_string_literal </i> <code>+</code> <i> utf8_sconst </i> </dd>
<dt><i>bracketed_string_literal</i> &rarr;</dt>
<dd>
 <i> composed_string_literal </i> <br/><b>|</b> <code>(</code> <i> composed_string_literal </i> <code>)</code> </dd>
<dt><i>single_initializer</i> &rarr;</dt>
<dd>
 <i> expression </i> <br/><b>|</b> <code>{</code> <i> single_initializer_list </i> <code>}</code> <br/><b>|</b> <code>{</code> <i> single_initializer_list </i> <code>,</code> <code>}</code> </dd>
<dt><i>initializer</i> &rarr;</dt>
<dd>
 <i> single_initializer </i> <br/><b>|</b> <code>(</code> <i> single_initializer </i> <code>,</code> <i> single_initializer_list </i> <code>)</code> </dd>
<dt><i>single_initializer_list</i> &rarr;</dt>
<dd>
 <i> single_initializer </i> <br/><b>|</b> <i> single_initializer_list </i> <code>,</code> <i> single_initializer </i> </dd>
<dt><i>single_initializer</i> &rarr;</dt>
<dd>
 <code>{</code> <i> designated_struct_initializer_list </i> <code>}</code> <br/><b>|</b> <code>{</code> <i> designated_struct_initializer_list </i> <code>,</code> <code>}</code> <br/><b>|</b> <code>{</code> <i> designated_struct_initializer_list </i> <code>,</code> <code>...</code> <code>}</code> </dd>
<dt><i>designated_struct_initializer</i> &rarr;</dt>
<dd>
 <code>.</code> <i> ident </i> <code>=</code> <i> single_initializer </i> </dd>
<dt><i>designated_struct_initializer_list</i> &rarr;</dt>
<dd>
 <i> designated_struct_initializer </i> <br/><b>|</b> <i> designated_struct_initializer_list </i> <code>,</code> <i> designated_struct_initializer </i> </dd>
<dt><i>statement</i> &rarr;</dt>
<dd>
 <i> statement_except_hashif </i> </dd>
<dt><i>statement_except_hashif</i> &rarr;</dt>
<dd>
 <i> compound_statement </i> <br/><b>|</b> <i> local </i> <code>;</code> <br/><b>|</b> <i> assign_stmt </i> <code>;</code> <br/><b>|</b> <i> assignop </i> <code>;</code> </dd>
<dt><i>assign_stmt</i> &rarr;</dt>
<dd>
 <i> assign_chain </i> <br/><b>|</b> <i> tuple_literal </i> <code>=</code> <i> initializer </i> </dd>
<dt><i>assign_chain</i> &rarr;</dt>
<dd>
 <i> expression </i> <code>=</code> <i> assign_chain </i> <br/><b>|</b> <i> expression </i> <code>=</code> <i> initializer </i> </dd>
<dt><i>tuple_literal</i> &rarr;</dt>
<dd>
 <code>(</code> <i> expression </i> <code>,</code> <i> expression_list_ntc_nonempty </i> <code>)</code> </dd>
<dt><i>statement_except_hashif</i> &rarr;</dt>
<dd>
 <code>;</code> <br/><b>|</b> <i> expression </i> <code>;</code> <br/><b>|</b> <code>if</code> <code>(</code> <i> expression </i> <code>)</code> <i> statement </i> <br/><b>|</b> <code>if</code> <code>(</code> <i> expression </i> <code>)</code> <i> statement </i> <code>else</code> <i> statement </i> </dd>
<dt><i>statement</i> &rarr;</dt>
<dd>
 <code>#if</code> <code>(</code> <i> expression </i> <code>)</code> <i> statement </i> <br/><b>|</b> <code>#if</code> <code>(</code> <i> expression </i> <code>)</code> <i> statement </i> <code>#else</code> <i> statement </i> </dd>
<dt><i>statement_except_hashif</i> &rarr;</dt>
<dd>
 <code>while</code> <code>(</code> <i> expression </i> <code>)</code> <i> statement </i> <br/><b>|</b> <code>do</code> <i> statement </i> <code>while</code> <code>(</code> <i> expression </i> <code>)</code> <code>;</code> </dd>
<dt><i>for_post</i> &rarr;</dt>
<dd>
 &lt;empty&gt; <br/><b>|</b> <i> for_post_nonempty </i> </dd>
<dt><i>for_post_nonempty</i> &rarr;</dt>
<dd>
 <i> for_post_one </i> <br/><b>|</b> <i> for_post_nonempty </i> <code>,</code> <i> for_post_one </i> </dd>
<dt><i>for_post_one</i> &rarr;</dt>
<dd>
 <i> assign_stmt </i> <br/><b>|</b> <i> assignop </i> <br/><b>|</b> <i> expression </i> </dd>
<dt><i>for_pre</i> &rarr;</dt>
<dd>
 <i> local </i> <br/><b>|</b> <i> for_post </i> </dd>
<dt><i>statement_except_hashif</i> &rarr;</dt>
<dd>
 <code>for</code> <code>(</code> <i> for_pre </i> <code>;</code> <i> expression_opt </i> <code>;</code> <i> for_post </i> <code>)</code> <i> statement </i> <br/><b>|</b> <code>switch</code> <code>(</code> <i> expression </i> <code>)</code> <code>{</code> <i> stmt_or_case_list </i> <code>}</code> </dd>
<dt><i>stmt_or_case</i> &rarr;</dt>
<dd>
 <i> statement_except_hashif </i> <br/><b>|</b> <i> cond_case_statement </i> <br/><b>|</b> <i> case_statement </i> </dd>
<dt><i>cond_case_statement</i> &rarr;</dt>
<dd>
 <code>#if</code> <code>(</code> <i> expression </i> <code>)</code> <code>{</code> <i> stmt_or_case_list </i> <code>}</code> <br/><b>|</b> <code>#if</code> <code>(</code> <i> expression </i> <code>)</code> <code>{</code> <i> stmt_or_case_list </i> <code>}</code> <code>#else</code> <code>{</code> <i> stmt_or_case_list </i> <code>}</code> </dd>
<dt><i>stmt_or_case_list</i> &rarr;</dt>
<dd>
 &lt;empty&gt; <br/><b>|</b> <i> stmt_or_case_list </i> <i> stmt_or_case </i> </dd>
<dt><i>statement_except_hashif</i> &rarr;</dt>
<dd>
 <code>delete</code> <i> expression </i> <code>;</code> <br/><b>|</b> <code>try</code> <i> statement </i> <code>catch</code> <i> statement </i> <br/><b>|</b> <code>after</code> <i> expression </i> <i>identifier</i> <code>:</code> <i> expression </i> <code>;</code> </dd>
<dt><i>ident_list</i> &rarr;</dt>
<dd>
 &lt;empty&gt; <br/><b>|</b> <i> nonempty_ident_list </i> </dd>
<dt><i>nonempty_ident_list</i> &rarr;</dt>
<dd>
 <i> ident </i> <br/><b>|</b> <i> nonempty_ident_list </i> <code>,</code> <i> ident </i> </dd>
<dt><i>ident_or_discard_list</i> &rarr;</dt>
<dd>
 &lt;empty&gt; <br/><b>|</b> <i> nonempty_ident_or_discard_list </i> </dd>
<dt><i>nonempty_ident_or_discard_list</i> &rarr;</dt>
<dd>
 <i> ident_or_discard </i> <br/><b>|</b> <i> nonempty_ident_or_discard_list </i> <code>,</code> <i> ident_or_discard </i> </dd>
<dt><i>statement_except_hashif</i> &rarr;</dt>
<dd>
 <code>after</code> <i> expression </i> <code>-&gt;</code> <code>(</code> <i> ident_or_discard_list </i> <code>)</code> <code>:</code> <i> expression </i> <code>;</code> <br/><b>|</b> <code>after</code> <i> expression </i> <code>-&gt;</code> <i> ident </i> <code>:</code> <i> expression </i> <code>;</code> <br/><b>|</b> <code>after</code> <i> expression </i> <code>-&gt;</code> <i> discard </i> <code>:</code> <i> expression </i> <code>;</code> <br/><b>|</b> <code>after</code> <i> expression </i> <code>:</code> <i> expression </i> <code>;</code> <br/><b>|</b> <code>after</code> <code>:</code> <i> expression </i> <code>;</code> <br/><b>|</b> <code>assert</code> <i> expression </i> <code>;</code> </dd>
<dt><i>log_kind</i> &rarr;</dt>
<dd>
 <i>identifier</i> <br/><b>|</b> <code>error</code> </dd>
<dt><i>log_level</i> &rarr;</dt>
<dd>
 <i> expression </i> <code>then</code> <i> expression </i> <br/><b>|</b> <i> expression </i> </dd>
<dt><i>statement_except_hashif</i> &rarr;</dt>
<dd>
 <code>log</code> <i> log_kind </i> <code>,</code> <i> log_level </i> <code>,</code> <i> expression </i> <code>:</code> <i> bracketed_string_literal </i> <i> log_args </i> <code>;</code> <br/><b>|</b> <code>log</code> <i> log_kind </i> <code>,</code> <i> log_level </i> <code>:</code> <i> bracketed_string_literal </i> <i> log_args </i> <code>;</code> <br/><b>|</b> <code>log</code> <i> log_kind </i> <code>:</code> <i> bracketed_string_literal </i> <i> log_args </i> <code>;</code> </dd>
<dt><i>hashselect</i> &rarr;</dt>
<dd>
 <code>#select</code> </dd>
<dt><i>statement_except_hashif</i> &rarr;</dt>
<dd>
 <i> hashselect </i> <i> ident_or_discard </i> <code>in</code> <code>(</code> <i> expression </i> <code>)</code> <code>where</code> <code>(</code> <i> expression </i> <code>)</code> <i> statement </i> <i> hashelse </i> <i> statement </i> <br/><b>|</b> <code>foreach</code> <i> ident_or_discard </i> <code>in</code> <code>(</code> <i> expression </i> <code>)</code> <i> statement </i> <br/><b>|</b> <code>#foreach</code> <i> ident_or_discard </i> <code>in</code> <code>(</code> <i> expression </i> <code>)</code> <i> statement </i> </dd>
<dt><i>case_statement</i> &rarr;</dt>
<dd>
 <code>case</code> <i> expression </i> <code>:</code> <br/><b>|</b> <code>default</code> <code>:</code> </dd>
<dt><i>statement_except_hashif</i> &rarr;</dt>
<dd>
 <code>goto</code> <i> ident </i> <code>;</code> <br/><b>|</b> <code>break</code> <code>;</code> <br/><b>|</b> <code>continue</code> <code>;</code> <br/><b>|</b> <code>throw</code> <code>;</code> <br/><b>|</b> <code>return</code> <code>;</code> <br/><b>|</b> <code>return</code> <i> initializer </i> <code>;</code> <br/><b>|</b> <i> error_stmt </i> </dd>
<dt><i>error_stmt</i> &rarr;</dt>
<dd>
 <code>error</code> <code>;</code> <br/><b>|</b> <code>error</code> <i> bracketed_string_literal </i> <code>;</code> </dd>
<dt><i>statement_except_hashif</i> &rarr;</dt>
<dd>
 <i> warning_stmt </i> </dd>
<dt><i>warning_stmt</i> &rarr;</dt>
<dd>
 <code>_warning</code> <i> bracketed_string_literal </i> <code>;</code> </dd>
<dt><i>log_args</i> &rarr;</dt>
<dd>
 &lt;empty&gt; <br/><b>|</b> <i> log_args </i> <code>,</code> <i> expression </i> </dd>
<dt><i>compound_statement</i> &rarr;</dt>
<dd>
 <code>{</code> <i> statement_list </i> <code>}</code> </dd>
<dt><i>statement_list</i> &rarr;</dt>
<dd>
 &lt;empty&gt; <br/><b>|</b> <i> statement_list </i> <i> statement </i> </dd>
<dt><i>local_keyword</i> &rarr;</dt>
<dd>
 <code>local</code> </dd>
<dt><i>static</i> &rarr;</dt>
<dd>
 <code>session</code> </dd>
<dt><i>local_decl_kind</i> &rarr;</dt>
<dd>
 <i> local_keyword </i> <br/><b>|</b> <i> static </i> </dd>
<dt><i>local</i> &rarr;</dt>
<dd>
 <i> local_decl_kind </i> <i> cdecl_maybe_discarded </i> <br/><b>|</b> <code>saved</code> <i> cdecl_maybe_discarded </i> <br/><b>|</b> <i> local_decl_kind </i> <i> cdecl_maybe_discarded </i> <code>=</code> <i> initializer </i> <br/><b>|</b> <code>saved</code> <i> cdecl_maybe_discarded </i> <code>=</code> <i> initializer </i> <br/><b>|</b> <i> local_decl_kind </i> <code>(</code> <i> cdecl_maybe_discarded_list_nonempty </i> <code>)</code> <br/><b>|</b> <code>saved</code> <code>(</code> <i> cdecl_maybe_discarded_list_nonempty </i> <code>)</code> <br/><b>|</b> <i> local_decl_kind </i> <code>(</code> <i> cdecl_maybe_discarded_list_nonempty </i> <code>)</code> <code>=</code> <i> initializer </i> <br/><b>|</b> <code>saved</code> <code>(</code> <i> cdecl_maybe_discarded_list_nonempty </i> <code>)</code> <code>=</code> <i> initializer </i> </dd>
<dt><i>simple_array_list</i> &rarr;</dt>
<dd>
 &lt;empty&gt; <br/><b>|</b> <i> simple_array_list </i> <code>[</code> <i> expression </i> <code>]</code> </dd>
<dt><i>hook_decl</i> &rarr;</dt>
<dd>
 <code>hook</code> <code>(</code> <i> cdecl_maybe_discarded_list </i> <code>)</code> <i> ident </i> <i> simple_array_list </i> <code>;</code> </dd>
<dt><i>object</i> &rarr;</dt>
<dd>
 <i> hook_decl </i> </dd>
<dt><i>objident_list</i> &rarr;</dt>
<dd>
 <i> objident </i> <br/><b>|</b> <i> objident_list </i> <code>,</code> <i> objident </i> </dd>
<dt><i>objident_base</i> &rarr;</dt>
<dd>
 <i> ident </i> <br/><b>|</b> <code>register</code> </dd>
<dt><i>objident</i> &rarr;</dt>
<dd>
 <i> objident_base </i> <br/><b>|</b> <code>discard</code> </dd>
<dt><i>ident_or_discard</i> &rarr;</dt>
<dd>
 <i> ident </i> <br/><b>|</b> <i> discard </i> </dd>
<dt><i>discard</i> &rarr;</dt>
<dd>
 <code>discard</code> </dd>
<dt><i>ident</i> &rarr;</dt>
<dd>
 <code>attribute</code> <br/><b>|</b> <code>bank</code> <br/><b>|</b> <code>bitorder</code> <br/><b>|</b> <code>connect</code> <br/><b>|</b> <code>constant</code> <br/><b>|</b> <code>data</code> <br/><b>|</b> <code>device</code> <br/><b>|</b> <code>event</code> <br/><b>|</b> <code>field</code> <br/><b>|</b> <code>footer</code> <br/><b>|</b> <code>group</code> <br/><b>|</b> <code>header</code> <br/><b>|</b> <code>implement</code> <br/><b>|</b> <code>import</code> <br/><b>|</b> <code>interface</code> <br/><b>|</b> <code>loggroup</code> <br/><b>|</b> <code>method</code> <br/><b>|</b> <code>port</code> <br/><b>|</b> <code>size</code> <br/><b>|</b> <code>subdevice</code> <br/><b>|</b> <code>nothrow</code> <br/><b>|</b> <code>then</code> <br/><b>|</b> <code>throws</code> <br/><b>|</b> <code>_header</code> <br/><b>|</b> <code>provisional</code> <br/><b>|</b> <code>param</code> <br/><b>|</b> <code>saved</code> <br/><b>|</b> <code>independent</code> <br/><b>|</b> <code>startup</code> <br/><b>|</b> <code>memoized</code> <br/><b>|</b> <i>identifier</i> <br/><b>|</b> <code>class</code> <br/><b>|</b> <code>enum</code> <br/><b>|</b> <code>namespace</code> <br/><b>|</b> <code>private</code> <br/><b>|</b> <code>protected</code> <br/><b>|</b> <code>public</code> <br/><b>|</b> <code>restrict</code> <br/><b>|</b> <code>union</code> <br/><b>|</b> <code>using</code> <br/><b>|</b> <code>virtual</code> <br/><b>|</b> <code>volatile</code> <br/><b>|</b> <code>call</code> <br/><b>|</b> <code>auto</code> <br/><b>|</b> <code>static</code> <br/><b>|</b> <code>select</code> <br/><b>|</b> <code>async</code> <br/><b>|</b> <code>await</code> <br/><b>|</b> <code>with</code> </dd>
</dl>
