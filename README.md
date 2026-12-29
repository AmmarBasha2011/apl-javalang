Last updated: 2026-12-04

# مكتبة javalang للغة APL

مكتبة javalang للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `javalang`.

## التثبيت

```
عمار مكتبة تحميل javalang
```

أو من داخل مشروعك:

```apl
استورد javalang
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `javalang`، فلازم تكون متسطبة:

```
pip install javalang
```

## الكلمات اللي بتضيفها

**280 عنصراً عربياً** (الدوال: 278، الثوابت: 2).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `جافالانج_است_حمّل` | `javalang.ast.load` | دالة |
| `جافالانج_است_فرّغ` | `javalang.ast.dump` | دالة |
| `جافالانج_است_ميتا_نود` | `javalang.ast.MetaNode` | دالة |
| `جافالانج_است_نود` | `javalang.ast.Node` | دالة |
| `جافالانج_است_نود_صفّي` | `javalang.ast.Node.filter` | دالة |
| `جافالانج_است_والك_تري` | `javalang.ast.walk_tree` | دالة |
| `جافالانج_بارس_بارس` | `javalang.parse.parse` | دالة |
| `جافالانج_بارس_بارس_كونستروكتور_سيجناتور` | `javalang.parse.parse_constructor_signature` | دالة |
| `جافالانج_بارس_بارس_ميمبير_سيجناتور` | `javalang.parse.parse_member_signature` | دالة |
| `جافالانج_بارس_بارس_نوع` | `javalang.parse.parse_type` | دالة |
| `جافالانج_بارس_بارس_نوع_سيجناتور` | `javalang.parse.parse_type_signature` | دالة |
| `جافالانج_بارس_بارس_يكسبريسيون` | `javalang.parse.parse_expression` | دالة |
| `جافالانج_بارسير_بارس` | `javalang.parser.parse` | دالة |
| `جافالانج_بارسير_بارس_ديبوج` | `javalang.parser.parse_debug` | دالة |
| `جافالانج_بارسير_بارسير` | `javalang.parser.Parser` | دالة |
| `جافالانج_بارسير_بارسير_اكسيبت` | `javalang.parser.Parser.accept` | دالة |
| `جافالانج_بارسير_بارسير_بارس` | `javalang.parser.Parser.parse` | دالة |
| `جافالانج_بارسير_بارسير_بارس_ارجومينتس` | `javalang.parser.Parser.parse_arguments` | دالة |
| `جافالانج_بارسير_بارسير_بارس_اري_ديمينسيون` | `javalang.parser.Parser.parse_array_dimension` | دالة |
| `جافالانج_بارسير_بارسير_بارس_اري_كريتور_ريست` | `javalang.parser.Parser.parse_array_creator_rest` | دالة |
| `جافالانج_بارسير_بارسير_بارس_اري_ينيتياليزير` | `javalang.parser.Parser.parse_array_initializer` | دالة |
| `جافالانج_بارسير_بارسير_بارس_انوتاتيون` | `javalang.parser.Parser.parse_annotation` | دالة |
| `جافالانج_بارسير_بارسير_بارس_انوتاتيون_ميثود_ور_كونستانت_ريست` | `javalang.parser.Parser.parse_annotation_method_or_constant_rest` | دالة |
| `جافالانج_بارسير_بارسير_بارس_انوتاتيون_نوع_بودي` | `javalang.parser.Parser.parse_annotation_type_body` | دالة |
| `جافالانج_بارسير_بارسير_بارس_انوتاتيون_نوع_ديكلاراتيون` | `javalang.parser.Parser.parse_annotation_type_declaration` | دالة |
| `جافالانج_بارسير_بارسير_بارس_انوتاتيون_نوع_يليمينت_ديكلاراتيون` | `javalang.parser.Parser.parse_annotation_type_element_declaration` | دالة |
| `جافالانج_بارسير_بارسير_بارس_انوتاتيون_نوع_يليمينت_ديكلاراتيونس` | `javalang.parser.Parser.parse_annotation_type_element_declarations` | دالة |
| `جافالانج_بارسير_بارسير_بارس_انوتاتيون_يليمينت` | `javalang.parser.Parser.parse_annotation_element` | دالة |
| `جافالانج_بارسير_بارسير_بارس_انوتاتيونس` | `javalang.parser.Parser.parse_annotations` | دالة |
| `جافالانج_بارسير_بارسير_بارس_بار_يكسبريسيون` | `javalang.parser.Parser.parse_par_expression` | دالة |
| `جافالانج_بارسير_بارسير_بارس_باسيك_نوع` | `javalang.parser.Parser.parse_basic_type` | دالة |
| `جافالانج_بارسير_بارسير_بارس_بريماري` | `javalang.parser.Parser.parse_primary` | دالة |
| `جافالانج_بارسير_بارسير_بارس_بلوك` | `javalang.parser.Parser.parse_block` | دالة |
| `جافالانج_بارسير_بارسير_بارس_بلوك_ستاتيمينت` | `javalang.parser.Parser.parse_block_statement` | دالة |
| `جافالانج_بارسير_بارسير_بارس_جينيريك_ميثود_ور_كونستروكتور_ديكلاراتيون` | `javalang.parser.Parser.parse_generic_method_or_constructor_declaration` | دالة |
| `جافالانج_بارسير_بارسير_بارس_ريساورك` | `javalang.parser.Parser.parse_resource` | دالة |
| `جافالانج_بارسير_بارسير_بارس_ريساورك_سبيسيفيكاتيون` | `javalang.parser.Parser.parse_resource_specification` | دالة |
| `جافالانج_بارسير_بارسير_بارس_ريفيرينك_نوع` | `javalang.parser.Parser.parse_reference_type` | دالة |
| `جافالانج_بارسير_بارسير_بارس_ستاتيمينت` | `javalang.parser.Parser.parse_statement` | دالة |
| `جافالانج_بارسير_بارسير_بارس_سوبير_سوفيكس` | `javalang.parser.Parser.parse_super_suffix` | دالة |
| `جافالانج_بارسير_بارسير_بارس_سويتش_بلوك_ستاتيمينت_جراوبس` | `javalang.parser.Parser.parse_switch_block_statement_groups` | دالة |
| `جافالانج_بارسير_بارسير_بارس_سويتش_بلوك_ستاتيمينت_جمّع` | `javalang.parser.Parser.parse_switch_block_statement_group` | دالة |
| `جافالانج_بارسير_بارسير_بارس_سيليكتور` | `javalang.parser.Parser.parse_selector` | دالة |
| `جافالانج_بارسير_بارسير_بارس_فاريابل_ديكلاتورس` | `javalang.parser.Parser.parse_variable_declators` | دالة |
| `جافالانج_بارسير_بارسير_بارس_فاريابل_ديكلاراتور` | `javalang.parser.Parser.parse_variable_declarator` | دالة |
| `جافالانج_بارسير_بارسير_بارس_فاريابل_ديكلاراتور_ريست` | `javalang.parser.Parser.parse_variable_declarator_rest` | دالة |
| `جافالانج_بارسير_بارسير_بارس_فاريابل_ديكلاراتورس` | `javalang.parser.Parser.parse_variable_declarators` | دالة |
| `جافالانج_بارسير_بارسير_بارس_فاريابل_موديفيرس` | `javalang.parser.Parser.parse_variable_modifiers` | دالة |
| `جافالانج_بارسير_بارسير_بارس_فاريابل_ينيتياليزير` | `javalang.parser.Parser.parse_variable_initializer` | دالة |
| `جافالانج_بارسير_بارسير_بارس_فور_فار_كونترول` | `javalang.parser.Parser.parse_for_var_control` | دالة |
| `جافالانج_بارسير_بارسير_بارس_فور_فار_كونترول_ريست` | `javalang.parser.Parser.parse_for_var_control_rest` | دالة |
| `جافالانج_بارسير_بارسير_بارس_فور_فاريابل_ديكلاراتور_ريست` | `javalang.parser.Parser.parse_for_variable_declarator_rest` | دالة |
| `جافالانج_بارسير_بارسير_بارس_فور_كونترول` | `javalang.parser.Parser.parse_for_control` | دالة |
| `جافالانج_بارسير_بارسير_بارس_فور_ينيت_ور_حدّث` | `javalang.parser.Parser.parse_for_init_or_update` | دالة |
| `جافالانج_بارسير_بارسير_بارس_فورمال_باراميتيرس` | `javalang.parser.Parser.parse_formal_parameters` | دالة |
| `جافالانج_بارسير_بارسير_بارس_فويد_ميثود_ديكلاراتور_ريست` | `javalang.parser.Parser.parse_void_method_declarator_rest` | دالة |
| `جافالانج_بارسير_بارسير_بارس_فويد_ينتيرفاك_ميثود_ديكلاراتور_ريست` | `javalang.parser.Parser.parse_void_interface_method_declarator_rest` | دالة |
| `جافالانج_بارسير_بارسير_بارس_فيلد_ديكلاراتورس_ريست` | `javalang.parser.Parser.parse_field_declarators_rest` | دالة |
| `جافالانج_بارسير_بارسير_بارس_كاتش_كلاوس` | `javalang.parser.Parser.parse_catch_clause` | دالة |
| `جافالانج_بارسير_بارسير_بارس_كاتشيس` | `javalang.parser.Parser.parse_catches` | دالة |
| `جافالانج_بارسير_بارسير_بارس_كريتور` | `javalang.parser.Parser.parse_creator` | دالة |
| `جافالانج_بارسير_بارسير_بارس_كريتيد_اسم` | `javalang.parser.Parser.parse_created_name` | دالة |
| `جافالانج_بارسير_بارسير_بارس_كلاس_بودي` | `javalang.parser.Parser.parse_class_body` | دالة |
| `جافالانج_بارسير_بارسير_بارس_كلاس_بودي_ديكلاراتيون` | `javalang.parser.Parser.parse_class_body_declaration` | دالة |
| `جافالانج_بارسير_بارسير_بارس_كلاس_كريتور_ريست` | `javalang.parser.Parser.parse_class_creator_rest` | دالة |
| `جافالانج_بارسير_بارسير_بارس_كلاس_ور_ينتيرفاك_ديكلاراتيون` | `javalang.parser.Parser.parse_class_or_interface_declaration` | دالة |
| `جافالانج_بارسير_بارسير_بارس_كواليفيد_يدينتيفير` | `javalang.parser.Parser.parse_qualified_identifier` | دالة |
| `جافالانج_بارسير_بارسير_بارس_كواليفيد_يدينتيفير_قائمة` | `javalang.parser.Parser.parse_qualified_identifier_list` | دالة |
| `جافالانج_بارسير_بارسير_بارس_كومبيلاتيون_ونيت` | `javalang.parser.Parser.parse_compilation_unit` | دالة |
| `جافالانج_بارسير_بارسير_بارس_كونستانت_ديكلاراتور` | `javalang.parser.Parser.parse_constant_declarator` | دالة |
| `جافالانج_بارسير_بارسير_بارس_كونستانت_ديكلاراتور_ريست` | `javalang.parser.Parser.parse_constant_declarator_rest` | دالة |
| `جافالانج_بارسير_بارسير_بارس_كونستانت_ديكلاراتورس_ريست` | `javalang.parser.Parser.parse_constant_declarators_rest` | دالة |
| `جافالانج_بارسير_بارسير_بارس_كونستروكتور_ديكلاراتور_ريست` | `javalang.parser.Parser.parse_constructor_declarator_rest` | دالة |
| `جافالانج_بارسير_بارسير_بارس_لامبدا_ميثود_بودي` | `javalang.parser.Parser.parse_lambda_method_body` | دالة |
| `جافالانج_بارسير_بارسير_بارس_لامبدا_يكسبريسيون` | `javalang.parser.Parser.parse_lambda_expression` | دالة |
| `جافالانج_بارسير_بارسير_بارس_لوكال_فاريابل_ديكلاراتيون_ستاتيمينت` | `javalang.parser.Parser.parse_local_variable_declaration_statement` | دالة |
| `جافالانج_بارسير_بارسير_بارس_ليتيرال` | `javalang.parser.Parser.parse_literal` | دالة |
| `جافالانج_بارسير_بارسير_بارس_موديفيرس` | `javalang.parser.Parser.parse_modifiers` | دالة |
| `جافالانج_بارسير_بارسير_بارس_ميثود_ديكلاراتور_ريست` | `javalang.parser.Parser.parse_method_declarator_rest` | دالة |
| `جافالانج_بارسير_بارسير_بارس_ميثود_ريفيرينك` | `javalang.parser.Parser.parse_method_reference` | دالة |
| `جافالانج_بارسير_بارسير_بارس_ميثود_ور_فيلد_ديكلاراكتيون` | `javalang.parser.Parser.parse_method_or_field_declaraction` | دالة |
| `جافالانج_بارسير_بارسير_بارس_ميثود_ور_فيلد_ريست` | `javalang.parser.Parser.parse_method_or_field_rest` | دالة |
| `جافالانج_بارسير_بارسير_بارس_ميمبير_ديكلاراتيون` | `javalang.parser.Parser.parse_member_declaration` | دالة |
| `جافالانج_بارسير_بارسير_بارس_نورمال_كلاس_ديكلاراتيون` | `javalang.parser.Parser.parse_normal_class_declaration` | دالة |
| `جافالانج_بارسير_بارسير_بارس_نورمال_ينتيرفاك_ديكلاراتيون` | `javalang.parser.Parser.parse_normal_interface_declaration` | دالة |
| `جافالانج_بارسير_بارسير_بارس_نوع` | `javalang.parser.Parser.parse_type` | دالة |
| `جافالانج_بارسير_بارسير_بارس_نوع_ارجومينت` | `javalang.parser.Parser.parse_type_argument` | دالة |
| `جافالانج_بارسير_بارسير_بارس_نوع_ارجومينتس` | `javalang.parser.Parser.parse_type_arguments` | دالة |
| `جافالانج_بارسير_بارسير_بارس_نوع_ارجومينتس_ور_دياموند` | `javalang.parser.Parser.parse_type_arguments_or_diamond` | دالة |
| `جافالانج_بارسير_بارسير_بارس_نوع_باراميتير` | `javalang.parser.Parser.parse_type_parameter` | دالة |
| `جافالانج_بارسير_بارسير_بارس_نوع_باراميتيرس` | `javalang.parser.Parser.parse_type_parameters` | دالة |
| `جافالانج_بارسير_بارسير_بارس_نوع_ديكلاراتيون` | `javalang.parser.Parser.parse_type_declaration` | دالة |
| `جافالانج_بارسير_بارسير_بارس_نوع_قائمة` | `javalang.parser.Parser.parse_type_list` | دالة |
| `جافالانج_بارسير_بارسير_بارس_نونويلدكارد_نوع_ارجومينتس` | `javalang.parser.Parser.parse_nonwildcard_type_arguments` | دالة |
| `جافالانج_بارسير_بارسير_بارس_نونويلدكارد_نوع_ارجومينتس_ور_دياموند` | `javalang.parser.Parser.parse_nonwildcard_type_arguments_or_diamond` | دالة |
| `جافالانج_بارسير_بارسير_بارس_يدينتيفير` | `javalang.parser.Parser.parse_identifier` | دالة |
| `جافالانج_بارسير_بارسير_بارس_يدينتيفير_سوفيكس` | `javalang.parser.Parser.parse_identifier_suffix` | دالة |
| `جافالانج_بارسير_بارسير_بارس_يكسبريسيون` | `javalang.parser.Parser.parse_expression` | دالة |
| `جافالانج_بارسير_بارسير_بارس_يكسبريسيون_2` | `javalang.parser.Parser.parse_expression_2` | دالة |
| `جافالانج_بارسير_بارسير_بارس_يكسبريسيون_2_ريست` | `javalang.parser.Parser.parse_expression_2_rest` | دالة |
| `جافالانج_بارسير_بارسير_بارس_يكسبريسيون_3` | `javalang.parser.Parser.parse_expression_3` | دالة |
| `جافالانج_بارسير_بارسير_بارس_يكسبريسيونل` | `javalang.parser.Parser.parse_expressionl` | دالة |
| `جافالانج_بارسير_بارسير_بارس_يكسبليسيت_جينيريك_ينفوكاتيون` | `javalang.parser.Parser.parse_explicit_generic_invocation` | دالة |
| `جافالانج_بارسير_بارسير_بارس_يكسبليسيت_جينيريك_ينفوكاتيون_سوفيكس` | `javalang.parser.Parser.parse_explicit_generic_invocation_suffix` | دالة |
| `جافالانج_بارسير_بارسير_بارس_يليمينت_قيم` | `javalang.parser.Parser.parse_element_values` | دالة |
| `جافالانج_بارسير_بارسير_بارس_يليمينت_قيمة` | `javalang.parser.Parser.parse_element_value` | دالة |
| `جافالانج_بارسير_بارسير_بارس_يليمينت_قيمة_أزواج` | `javalang.parser.Parser.parse_element_value_pairs` | دالة |
| `جافالانج_بارسير_بارسير_بارس_يليمينت_قيمة_اري_ينيتياليزير` | `javalang.parser.Parser.parse_element_value_array_initializer` | دالة |
| `جافالانج_بارسير_بارسير_بارس_يليمينت_قيمة_زوج` | `javalang.parser.Parser.parse_element_value_pair` | دالة |
| `جافالانج_بارسير_بارسير_بارس_يمبورت_ديكلاراتيون` | `javalang.parser.Parser.parse_import_declaration` | دالة |
| `جافالانج_بارسير_بارسير_بارس_ينتيرفاك_بودي` | `javalang.parser.Parser.parse_interface_body` | دالة |
| `جافالانج_بارسير_بارسير_بارس_ينتيرفاك_بودي_ديكلاراتيون` | `javalang.parser.Parser.parse_interface_body_declaration` | دالة |
| `جافالانج_بارسير_بارسير_بارس_ينتيرفاك_جينيريك_ميثود_ديكلاراتور` | `javalang.parser.Parser.parse_interface_generic_method_declarator` | دالة |
| `جافالانج_بارسير_بارسير_بارس_ينتيرفاك_ميثود_ديكلاراتور_ريست` | `javalang.parser.Parser.parse_interface_method_declarator_rest` | دالة |
| `جافالانج_بارسير_بارسير_بارس_ينتيرفاك_ميثود_ور_فيلد_ديكلاراتيون` | `javalang.parser.Parser.parse_interface_method_or_field_declaration` | دالة |
| `جافالانج_بارسير_بارسير_بارس_ينتيرفاك_ميثود_ور_فيلد_ريست` | `javalang.parser.Parser.parse_interface_method_or_field_rest` | دالة |
| `جافالانج_بارسير_بارسير_بارس_ينتيرفاك_ميمبير_ديكلاراتيون` | `javalang.parser.Parser.parse_interface_member_declaration` | دالة |
| `جافالانج_بارسير_بارسير_بارس_ينفيكس_وبيراتور` | `javalang.parser.Parser.parse_infix_operator` | دالة |
| `جافالانج_بارسير_بارسير_بارس_ينوم_بودي` | `javalang.parser.Parser.parse_enum_body` | دالة |
| `جافالانج_بارسير_بارسير_بارس_ينوم_ديكلاراتيون` | `javalang.parser.Parser.parse_enum_declaration` | دالة |
| `جافالانج_بارسير_بارسير_بارس_ينوم_كونستانت` | `javalang.parser.Parser.parse_enum_constant` | دالة |
| `جافالانج_بارسير_بارسير_بارس_ينير_كريتور` | `javalang.parser.Parser.parse_inner_creator` | دالة |
| `جافالانج_بارسير_بارسير_بويلد_بيناري_وبيراتيون` | `javalang.parser.Parser.build_binary_operation` | دالة |
| `جافالانج_بارسير_بارسير_تري_اكسيبت` | `javalang.parser.Parser.try_accept` | دالة |
| `جافالانج_بارسير_بارسير_ضبط_ديبوج` | `javalang.parser.Parser.set_debug` | دالة |
| `جافالانج_بارسير_بارسير_هل_انوتاتيون` | `javalang.parser.Parser.is_annotation` | دالة |
| `جافالانج_بارسير_بارسير_هل_انوتاتيون_ديكلاراتيون` | `javalang.parser.Parser.is_annotation_declaration` | دالة |
| `جافالانج_بارسير_بارسير_واولد_اكسيبت` | `javalang.parser.Parser.would_accept` | دالة |
| `جافالانج_بارسير_بارسير_يليجال` | `javalang.parser.Parser.illegal` | دالة |
| `جافالانج_بارسير_جافا_بارسير_أساس_استثناء` | `javalang.parser.JavaParserBaseException` | دالة |
| `جافالانج_بارسير_جافا_بارسير_خطأ` | `javalang.parser.JavaParserError` | دالة |
| `جافالانج_بارسير_جافا_سينتاكس_خطأ` | `javalang.parser.JavaSyntaxError` | دالة |
| `جافالانج_تري_اري_سيليكتور` | `javalang.tree.ArraySelector` | دالة |
| `جافالانج_تري_اري_كريتور` | `javalang.tree.ArrayCreator` | دالة |
| `جافالانج_تري_اري_ينيتياليزير` | `javalang.tree.ArrayInitializer` | دالة |
| `جافالانج_تري_اسيجنمينت` | `javalang.tree.Assignment` | دالة |
| `جافالانج_تري_اسيرت_ستاتيمينت` | `javalang.tree.AssertStatement` | دالة |
| `جافالانج_تري_انوتاتيون` | `javalang.tree.Annotation` | دالة |
| `جافالانج_تري_انوتاتيون_ديكلاراتيون` | `javalang.tree.AnnotationDeclaration` | دالة |
| `جافالانج_تري_انوتاتيون_ميثود` | `javalang.tree.AnnotationMethod` | دالة |
| `جافالانج_تري_باسيك_نوع` | `javalang.tree.BasicType` | دالة |
| `جافالانج_تري_باكاج_ديكلاراتيون` | `javalang.tree.PackageDeclaration` | دالة |
| `جافالانج_تري_بريك_ستاتيمينت` | `javalang.tree.BreakStatement` | دالة |
| `جافالانج_تري_بريماري` | `javalang.tree.Primary` | دالة |
| `جافالانج_تري_بلوك_ستاتيمينت` | `javalang.tree.BlockStatement` | دالة |
| `جافالانج_تري_بيناري_وبيراتيون` | `javalang.tree.BinaryOperation` | دالة |
| `جافالانج_تري_تري_ريساورك` | `javalang.tree.TryResource` | دالة |
| `جافالانج_تري_تري_ستاتيمينت` | `javalang.tree.TryStatement` | دالة |
| `جافالانج_تري_تيرناري_يكسبريسيون` | `javalang.tree.TernaryExpression` | دالة |
| `جافالانج_تري_ثرو_ستاتيمينت` | `javalang.tree.ThrowStatement` | دالة |
| `جافالانج_تري_ثيس` | `javalang.tree.This` | دالة |
| `جافالانج_تري_دو_ستاتيمينت` | `javalang.tree.DoStatement` | دالة |
| `جافالانج_تري_دوكومينتيد` | `javalang.tree.Documented` | دالة |
| `جافالانج_تري_ديكلاراتيون` | `javalang.tree.Declaration` | دالة |
| `جافالانج_تري_ريتورن_ستاتيمينت` | `javalang.tree.ReturnStatement` | دالة |
| `جافالانج_تري_ريفيرينك_نوع` | `javalang.tree.ReferenceType` | دالة |
| `جافالانج_تري_ستاتيمينت` | `javalang.tree.Statement` | دالة |
| `جافالانج_تري_ستاتيمينت_يكسبريسيون` | `javalang.tree.StatementExpression` | دالة |
| `جافالانج_تري_سوبير_كونستروكتور_ينفوكاتيون` | `javalang.tree.SuperConstructorInvocation` | دالة |
| `جافالانج_تري_سوبير_ميثود_ينفوكاتيون` | `javalang.tree.SuperMethodInvocation` | دالة |
| `جافالانج_تري_سوبير_ميمبير_ريفيرينك` | `javalang.tree.SuperMemberReference` | دالة |
| `جافالانج_تري_سويتش_ستاتيمينت` | `javalang.tree.SwitchStatement` | دالة |
| `جافالانج_تري_سويتش_ستاتيمينت_كاس` | `javalang.tree.SwitchStatementCase` | دالة |
| `جافالانج_تري_سينتشرونيزيد_ستاتيمينت` | `javalang.tree.SynchronizedStatement` | دالة |
| `جافالانج_تري_فاريابل_ديكلاراتور` | `javalang.tree.VariableDeclarator` | دالة |
| `جافالانج_تري_فاريابل_ديكلاراتيون` | `javalang.tree.VariableDeclaration` | دالة |
| `جافالانج_تري_فور_ستاتيمينت` | `javalang.tree.ForStatement` | دالة |
| `جافالانج_تري_فور_كونترول` | `javalang.tree.ForControl` | دالة |
| `جافالانج_تري_فورمال_باراميتير` | `javalang.tree.FormalParameter` | دالة |
| `جافالانج_تري_فويد_كلاس_ريفيرينك` | `javalang.tree.VoidClassReference` | دالة |
| `جافالانج_تري_فيلد_ديكلاراتيون` | `javalang.tree.FieldDeclaration` | دالة |
| `جافالانج_تري_كاتش_كلاوس` | `javalang.tree.CatchClause` | دالة |
| `جافالانج_تري_كاتش_كلاوس_باراميتير` | `javalang.tree.CatchClauseParameter` | دالة |
| `جافالانج_تري_كاست` | `javalang.tree.Cast` | دالة |
| `جافالانج_تري_كريتور` | `javalang.tree.Creator` | دالة |
| `جافالانج_تري_كلاس_ديكلاراتيون` | `javalang.tree.ClassDeclaration` | دالة |
| `جافالانج_تري_كلاس_ريفيرينك` | `javalang.tree.ClassReference` | دالة |
| `جافالانج_تري_كلاس_كريتور` | `javalang.tree.ClassCreator` | دالة |
| `جافالانج_تري_كومبيلاتيون_ونيت` | `javalang.tree.CompilationUnit` | دالة |
| `جافالانج_تري_كونتينوي_ستاتيمينت` | `javalang.tree.ContinueStatement` | دالة |
| `جافالانج_تري_كونستانت_ديكلاراتيون` | `javalang.tree.ConstantDeclaration` | دالة |
| `جافالانج_تري_كونستروكتور_ديكلاراتيون` | `javalang.tree.ConstructorDeclaration` | دالة |
| `جافالانج_تري_لامبدا_يكسبريسيون` | `javalang.tree.LambdaExpression` | دالة |
| `جافالانج_تري_لوكال_فاريابل_ديكلاراتيون` | `javalang.tree.LocalVariableDeclaration` | دالة |
| `جافالانج_تري_ليتيرال` | `javalang.tree.Literal` | دالة |
| `جافالانج_تري_ميثود_ديكلاراتيون` | `javalang.tree.MethodDeclaration` | دالة |
| `جافالانج_تري_ميثود_ريفيرينك` | `javalang.tree.MethodReference` | دالة |
| `جافالانج_تري_ميثود_ينفوكاتيون` | `javalang.tree.MethodInvocation` | دالة |
| `جافالانج_تري_ميمبير` | `javalang.tree.Member` | دالة |
| `جافالانج_تري_ميمبير_ريفيرينك` | `javalang.tree.MemberReference` | دالة |
| `جافالانج_تري_نوع` | `javalang.tree.Type` | دالة |
| `جافالانج_تري_نوع_ارجومينت` | `javalang.tree.TypeArgument` | دالة |
| `جافالانج_تري_نوع_باراميتير` | `javalang.tree.TypeParameter` | دالة |
| `جافالانج_تري_نوع_ديكلاراتيون` | `javalang.tree.TypeDeclaration` | دالة |
| `جافالانج_تري_وهيل_ستاتيمينت` | `javalang.tree.WhileStatement` | دالة |
| `جافالانج_تري_يف_ستاتيمينت` | `javalang.tree.IfStatement` | دالة |
| `جافالانج_تري_يكسبريسيون` | `javalang.tree.Expression` | دالة |
| `جافالانج_تري_يكسبليسيت_كونستروكتور_ينفوكاتيون` | `javalang.tree.ExplicitConstructorInvocation` | دالة |
| `جافالانج_تري_يليمينت_اري_قيمة` | `javalang.tree.ElementArrayValue` | دالة |
| `جافالانج_تري_يليمينت_قيمة_زوج` | `javalang.tree.ElementValuePair` | دالة |
| `جافالانج_تري_يمبورت` | `javalang.tree.Import` | دالة |
| `جافالانج_تري_ينتيرفاك_ديكلاراتيون` | `javalang.tree.InterfaceDeclaration` | دالة |
| `جافالانج_تري_ينفوكاتيون` | `javalang.tree.Invocation` | دالة |
| `جافالانج_تري_ينفيريد_فورمال_باراميتير` | `javalang.tree.InferredFormalParameter` | دالة |
| `جافالانج_تري_ينهانسيد_فور_كونترول` | `javalang.tree.EnhancedForControl` | دالة |
| `جافالانج_تري_ينوم_بودي` | `javalang.tree.EnumBody` | دالة |
| `جافالانج_تري_ينوم_ديكلاراتيون` | `javalang.tree.EnumDeclaration` | دالة |
| `جافالانج_تري_ينوم_كونستانت_ديكلاراتيون` | `javalang.tree.EnumConstantDeclaration` | دالة |
| `جافالانج_تري_ينير_كلاس_كريتور` | `javalang.tree.InnerClassCreator` | دالة |
| `جافالانج_توكينيزير_انوتاتيون` | `javalang.tokenizer.Annotation` | دالة |
| `جافالانج_توكينيزير_باسيك_نوع` | `javalang.tokenizer.BasicType` | دالة |
| `جافالانج_توكينيزير_بوسيتيون` | `javalang.tokenizer.Position` | دالة |
| `جافالانج_توكينيزير_بولين` | `javalang.tokenizer.Boolean` | دالة |
| `جافالانج_توكينيزير_بيناري_ينتيجير` | `javalang.tokenizer.BinaryInteger` | دالة |
| `جافالانج_توكينيزير_تشاراكتير` | `javalang.tokenizer.Character` | دالة |
| `جافالانج_توكينيزير_توكينيز` | `javalang.tokenizer.tokenize` | دالة |
| `جافالانج_توكينيزير_جافا_توكين` | `javalang.tokenizer.JavaToken` | دالة |
| `جافالانج_توكينيزير_جافا_توكينيزير` | `javalang.tokenizer.JavaTokenizer` | دالة |
| `جافالانج_توكينيزير_جافا_توكينيزير_استهلك_وهيتيسباك` | `javalang.tokenizer.JavaTokenizer.consume_whitespace` | دالة |
| `جافالانج_توكينيزير_جافا_توكينيزير_اقرأ_بين_ينتيجير` | `javalang.tokenizer.JavaTokenizer.read_bin_integer` | دالة |
| `جافالانج_توكينيزير_جافا_توكينيزير_اقرأ_ديجيتس` | `javalang.tokenizer.JavaTokenizer.read_digits` | دالة |
| `جافالانج_توكينيزير_جافا_توكينيزير_اقرأ_ديسيمال_عشري_ور_ينتيجير` | `javalang.tokenizer.JavaTokenizer.read_decimal_float_or_integer` | دالة |
| `جافالانج_توكينيزير_جافا_توكينيزير_اقرأ_ديسيمال_ينتيجير` | `javalang.tokenizer.JavaTokenizer.read_decimal_integer` | دالة |
| `جافالانج_توكينيزير_جافا_توكينيزير_اقرأ_كومينت` | `javalang.tokenizer.JavaTokenizer.read_comment` | دالة |
| `جافالانج_توكينيزير_جافا_توكينيزير_اقرأ_نص` | `javalang.tokenizer.JavaTokenizer.read_string` | دالة |
| `جافالانج_توكينيزير_جافا_توكينيزير_اقرأ_هيكس_ينتيجير` | `javalang.tokenizer.JavaTokenizer.read_hex_integer` | دالة |
| `جافالانج_توكينيزير_جافا_توكينيزير_اقرأ_هيكس_ينتيجير_ور_عشري` | `javalang.tokenizer.JavaTokenizer.read_hex_integer_or_float` | دالة |
| `جافالانج_توكينيزير_جافا_توكينيزير_اقرأ_وكتال_ينتيجير` | `javalang.tokenizer.JavaTokenizer.read_octal_integer` | دالة |
| `جافالانج_توكينيزير_جافا_توكينيزير_اقرأ_يدينتيفير` | `javalang.tokenizer.JavaTokenizer.read_identifier` | دالة |
| `جافالانج_توكينيزير_جافا_توكينيزير_اقرأ_ينتيجير_ور_عشري` | `javalang.tokenizer.JavaTokenizer.read_integer_or_float` | دالة |
| `جافالانج_توكينيزير_جافا_توكينيزير_بر_توكينيز` | `javalang.tokenizer.JavaTokenizer.pre_tokenize` | دالة |
| `جافالانج_توكينيزير_جافا_توكينيزير_تري_سيباراتور` | `javalang.tokenizer.JavaTokenizer.try_separator` | دالة |
| `جافالانج_توكينيزير_جافا_توكينيزير_تري_وبيراتور` | `javalang.tokenizer.JavaTokenizer.try_operator` | دالة |
| `جافالانج_توكينيزير_جافا_توكينيزير_توكينيز` | `javalang.tokenizer.JavaTokenizer.tokenize` | دالة |
| `جافالانج_توكينيزير_جافا_توكينيزير_خطأ` | `javalang.tokenizer.JavaTokenizer.error` | دالة |
| `جافالانج_توكينيزير_جافا_توكينيزير_ديكود_بيانات` | `javalang.tokenizer.JavaTokenizer.decode_data` | دالة |
| `جافالانج_توكينيزير_جافا_توكينيزير_ريسيت` | `javalang.tokenizer.JavaTokenizer.reset` | دالة |
| `جافالانج_توكينيزير_جافا_توكينيزير_هل_جافا_يدينتيفير_بدء` | `javalang.tokenizer.JavaTokenizer.is_java_identifier_start` | دالة |
| `جافالانج_توكينيزير_ديسيمال_فلوتينج_بوينت` | `javalang.tokenizer.DecimalFloatingPoint` | دالة |
| `جافالانج_توكينيزير_ديسيمال_ينتيجير` | `javalang.tokenizer.DecimalInteger` | دالة |
| `جافالانج_توكينيزير_ريفورمات_توكينس` | `javalang.tokenizer.reformat_tokens` | دالة |
| `جافالانج_توكينيزير_سيباراتور` | `javalang.tokenizer.Separator` | دالة |
| `جافالانج_توكينيزير_فلوتينج_بوينت` | `javalang.tokenizer.FloatingPoint` | دالة |
| `جافالانج_توكينيزير_كيورد` | `javalang.tokenizer.Keyword` | دالة |
| `جافالانج_توكينيزير_ليتيرال` | `javalang.tokenizer.Literal` | دالة |
| `جافالانج_توكينيزير_ليكسير_خطأ` | `javalang.tokenizer.LexerError` | دالة |
| `جافالانج_توكينيزير_موديفير` | `javalang.tokenizer.Modifier` | دالة |
| `جافالانج_توكينيزير_نص` | `javalang.tokenizer.String` | دالة |
| `جافالانج_توكينيزير_نهاية_من_ينبوت` | `javalang.tokenizer.EndOfInput` | دالة |
| `جافالانج_توكينيزير_نول` | `javalang.tokenizer.Null` | دالة |
| `جافالانج_توكينيزير_هيكس_فلوتينج_بوينت` | `javalang.tokenizer.HexFloatingPoint` | دالة |
| `جافالانج_توكينيزير_هيكس_ينتيجير` | `javalang.tokenizer.HexInteger` | دالة |
| `جافالانج_توكينيزير_وبيراتور` | `javalang.tokenizer.Operator` | دالة |
| `جافالانج_توكينيزير_وبيراتور_هل_اسيجنمينت` | `javalang.tokenizer.Operator.is_assignment` | دالة |
| `جافالانج_توكينيزير_وبيراتور_هل_بريفيكس` | `javalang.tokenizer.Operator.is_prefix` | دالة |
| `جافالانج_توكينيزير_وبيراتور_هل_بوستفيكس` | `javalang.tokenizer.Operator.is_postfix` | دالة |
| `جافالانج_توكينيزير_وبيراتور_هل_ينفيكس` | `javalang.tokenizer.Operator.is_infix` | دالة |
| `جافالانج_توكينيزير_وكتال_ينتيجير` | `javalang.tokenizer.OctalInteger` | دالة |
| `جافالانج_توكينيزير_يدينتيفير` | `javalang.tokenizer.Identifier` | دالة |
| `جافالانج_توكينيزير_ينتيجير` | `javalang.tokenizer.Integer` | دالة |
| `جافالانج_جافادوك_اربط` | `javalang.javadoc.join` | دالة |
| `جافالانج_جافادوك_بارس` | `javalang.javadoc.parse` | دالة |
| `جافالانج_جافادوك_دوك_بلوك` | `javalang.javadoc.DocBlock` | دالة |
| `جافالانج_جافادوك_دوك_بلوك_أضف_بلوك` | `javalang.javadoc.DocBlock.add_block` | دالة |
| `جافالانج_وتيل_لوك_اهيد_قائمة_مكرر` | `javalang.util.LookAheadListIterator` | دالة |
| `جافالانج_وتيل_لوك_اهيد_قائمة_مكرر_آخر` | `javalang.util.LookAheadListIterator.last` | دالة |
| `جافالانج_وتيل_لوك_اهيد_قائمة_مكرر_اسحب_ماركير` | `javalang.util.LookAheadListIterator.pop_marker` | دالة |
| `جافالانج_وتيل_لوك_اهيد_قائمة_مكرر_التالي` | `javalang.util.LookAheadListIterator.next` | دالة |
| `جافالانج_وتيل_لوك_اهيد_قائمة_مكرر_بوش_ماركير` | `javalang.util.LookAheadListIterator.push_marker` | دالة |
| `جافالانج_وتيل_لوك_اهيد_قائمة_مكرر_ضبط_افتراضي` | `javalang.util.LookAheadListIterator.set_default` | دالة |
| `جافالانج_وتيل_لوك_اهيد_قائمة_مكرر_لوك` | `javalang.util.LookAheadListIterator.look` | دالة |
| `جافالانج_وتيل_لوك_اهيد_مكرر` | `javalang.util.LookAheadIterator` | دالة |
| `جافالانج_وتيل_لوك_اهيد_مكرر_آخر` | `javalang.util.LookAheadIterator.last` | دالة |
| `جافالانج_وتيل_لوك_اهيد_مكرر_اسحب_ماركير` | `javalang.util.LookAheadIterator.pop_marker` | دالة |
| `جافالانج_وتيل_لوك_اهيد_مكرر_التالي` | `javalang.util.LookAheadIterator.next` | دالة |
| `جافالانج_وتيل_لوك_اهيد_مكرر_بوش_ماركير` | `javalang.util.LookAheadIterator.push_marker` | دالة |
| `جافالانج_وتيل_لوك_اهيد_مكرر_ضبط_افتراضي` | `javalang.util.LookAheadIterator.set_default` | دالة |
| `جافالانج_وتيل_لوك_اهيد_مكرر_لوك` | `javalang.util.LookAheadIterator.look` | دالة |
| `جافالانج_بارسير_ينابل_DEBUG_سوبورت` | `javalang.parser.ENABLE_DEBUG_SUPPORT` | ثابت |
| `جافالانج_توكينيزير_وبيراتور_MAX_LEN` | `javalang.tokenizer.Operator.MAX_LEN` | ثابت |
