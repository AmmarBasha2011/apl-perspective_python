# مكتبة perspective_python للغة APL

مكتبة perspective للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `perspective`.

## التثبيت

```
عمار مكتبة تحميل perspective_python
```

أو من داخل مشروعك:

```apl
استورد perspective
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `perspective`، فلازم تكون متسطبة:

```
pip install perspective-python
```

## الكلمات اللي بتضيفها

**222 عنصراً عربياً** (الدوال: 222، الثوابت: 0).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `بيرسبيكتيف_اسينك_سيرفير` | `perspective.AsyncServer` | دالة |
| `بيرسبيكتيف_اسينك_سيرفير_بول` | `perspective.AsyncServer.poll` | دالة |
| `بيرسبيكتيف_اسينك_سيرفير_جديد_سيسيون` | `perspective.AsyncServer.new_session` | دالة |
| `بيرسبيكتيف_اسينك_كلينت` | `perspective.AsyncClient` | دالة |
| `بيرسبيكتيف_اسينك_كلينت_احذف_هوستيد_تابليس_حدّث` | `perspective.AsyncClient.remove_hosted_tables_update` | دالة |
| `بيرسبيكتيف_اسينك_كلينت_اربط` | `perspective.AsyncClient.join` | دالة |
| `بيرسبيكتيف_اسينك_كلينت_افتح_تابل` | `perspective.AsyncClient.open_table` | دالة |
| `بيرسبيكتيف_اسينك_كلينت_تابل` | `perspective.AsyncClient.table` | دالة |
| `بيرسبيكتيف_اسينك_كلينت_تيرمينات` | `perspective.AsyncClient.terminate` | دالة |
| `بيرسبيكتيف_اسينك_كلينت_جلب_اسم` | `perspective.AsyncClient.get_name` | دالة |
| `بيرسبيكتيف_اسينك_كلينت_جلب_سيرفير_اسم` | `perspective.AsyncClient.get_server_name` | دالة |
| `بيرسبيكتيف_اسينك_كلينت_جلب_سيرفير_ميتاداتا` | `perspective.AsyncClient.get_server_metadata` | دالة |
| `بيرسبيكتيف_اسينك_كلينت_جلب_ميتاداتا` | `perspective.AsyncClient.get_metadata` | دالة |
| `بيرسبيكتيف_اسينك_كلينت_جلب_هوستيد_تابل_ميتاداتا` | `perspective.AsyncClient.get_hosted_table_metadata` | دالة |
| `بيرسبيكتيف_اسينك_كلينت_جلب_هوستيد_تابل_ناميس` | `perspective.AsyncClient.get_hosted_table_names` | دالة |
| `بيرسبيكتيف_اسينك_كلينت_سيستيم_معلومات` | `perspective.AsyncClient.system_info` | دالة |
| `بيرسبيكتيف_اسينك_كلينت_عند_هوستيد_تابليس_حدّث` | `perspective.AsyncClient.on_hosted_tables_update` | دالة |
| `بيرسبيكتيف_اسينك_كلينت_هاندل_ريسبونس` | `perspective.AsyncClient.handle_response` | دالة |
| `بيرسبيكتيف_بروكسي_سيسيون` | `perspective.ProxySession` | دالة |
| `بيرسبيكتيف_بروكسي_سيسيون_أغلق` | `perspective.ProxySession.close` | دالة |
| `بيرسبيكتيف_بروكسي_سيسيون_هاندل_ريكويست` | `perspective.ProxySession.handle_request` | دالة |
| `بيرسبيكتيف_بروكسي_سيسيون_هاندل_ريكويست_اسينك` | `perspective.ProxySession.handle_request_async` | دالة |
| `بيرسبيكتيف_بيرسبيكتيف_ضبط_نوم_كبوس` | `perspective.perspective.set_num_cpus` | دالة |
| `بيرسبيكتيف_بيرسبيكتيف_فاليدات` | `perspective.perspective.validate` | دالة |
| `بيرسبيكتيف_بيرسبيكتيف_ميجرات` | `perspective.perspective.migrate` | دالة |
| `بيرسبيكتيف_بيرسبيكتيف_نوم_كبوس` | `perspective.perspective.num_cpus` | دالة |
| `بيرسبيكتيف_تابل` | `perspective.Table` | دالة |
| `بيرسبيكتيف_تابل_احذف` | `perspective.Table.delete` | دالة |
| `بيرسبيكتيف_تابل_احذف_2` | `perspective.Table.remove` | دالة |
| `بيرسبيكتيف_تابل_احذف_احذف` | `perspective.Table.remove_delete` | دالة |
| `بيرسبيكتيف_تابل_امسح` | `perspective.Table.clear` | دالة |
| `بيرسبيكتيف_تابل_جلب_اسم` | `perspective.Table.get_name` | دالة |
| `بيرسبيكتيف_تابل_جلب_حد` | `perspective.Table.get_limit` | دالة |
| `بيرسبيكتيف_تابل_جلب_فهرس` | `perspective.Table.get_index` | دالة |
| `بيرسبيكتيف_تابل_جلب_كلينت` | `perspective.Table.get_client` | دالة |
| `بيرسبيكتيف_تابل_حجم` | `perspective.Table.size` | دالة |
| `بيرسبيكتيف_تابل_حدّث` | `perspective.Table.update` | دالة |
| `بيرسبيكتيف_تابل_ديسكريب` | `perspective.Table.describe` | دالة |
| `بيرسبيكتيف_تابل_ريبلاك` | `perspective.Table.replace` | دالة |
| `بيرسبيكتيف_تابل_ستشيما` | `perspective.Table.schema` | دالة |
| `بيرسبيكتيف_تابل_عرض` | `perspective.Table.view` | دالة |
| `بيرسبيكتيف_تابل_عند_احذف` | `perspective.Table.on_delete` | دالة |
| `بيرسبيكتيف_تابل_فاليدات_يكسبريسيونس` | `perspective.Table.validate_expressions` | دالة |
| `بيرسبيكتيف_تابل_كولومنس` | `perspective.Table.columns` | دالة |
| `بيرسبيكتيف_تابل_ماك_بورت` | `perspective.Table.make_port` | دالة |
| `بيرسبيكتيف_تابل_ميتاداتا` | `perspective.Table.metadata` | دالة |
| `بيرسبيكتيف_سيرفير` | `perspective.Server` | دالة |
| `بيرسبيكتيف_سيرفير_بول` | `perspective.Server.poll` | دالة |
| `بيرسبيكتيف_سيرفير_جديد_سيسيون` | `perspective.Server.new_session` | دالة |
| `بيرسبيكتيف_سيرفير_جديد_لوكال_كلينت` | `perspective.Server.new_local_client` | دالة |
| `بيرسبيكتيف_عرض` | `perspective.View` | دالة |
| `بيرسبيكتيف_عرض_إلى_ارو` | `perspective.View.to_arrow` | دالة |
| `بيرسبيكتيف_عرض_إلى_بانداس` | `perspective.View.to_pandas` | دالة |
| `بيرسبيكتيف_عرض_إلى_بولارس` | `perspective.View.to_polars` | دالة |
| `بيرسبيكتيف_عرض_إلى_جسون` | `perspective.View.to_json` | دالة |
| `بيرسبيكتيف_عرض_إلى_جسون_نص` | `perspective.View.to_json_string` | دالة |
| `بيرسبيكتيف_عرض_إلى_داتافرام` | `perspective.View.to_dataframe` | دالة |
| `بيرسبيكتيف_عرض_إلى_ريكوردس` | `perspective.View.to_records` | دالة |
| `بيرسبيكتيف_عرض_إلى_كسف` | `perspective.View.to_csv` | دالة |
| `بيرسبيكتيف_عرض_إلى_كولومنس` | `perspective.View.to_columns` | دالة |
| `بيرسبيكتيف_عرض_إلى_كولومنس_نص` | `perspective.View.to_columns_string` | دالة |
| `بيرسبيكتيف_عرض_إلى_ندجسون` | `perspective.View.to_ndjson` | دالة |
| `بيرسبيكتيف_عرض_احذف` | `perspective.View.delete` | دالة |
| `بيرسبيكتيف_عرض_احذف_احذف` | `perspective.View.remove_delete` | دالة |
| `بيرسبيكتيف_عرض_احذف_احذف_2` | `perspective.View.remove_remove` | دالة |
| `بيرسبيكتيف_عرض_احذف_حدّث` | `perspective.View.remove_update` | دالة |
| `بيرسبيكتيف_عرض_اطوِ` | `perspective.View.collapse` | دالة |
| `بيرسبيكتيف_عرض_جلب_أدنى_أقصى` | `perspective.View.get_min_max` | دالة |
| `بيرسبيكتيف_عرض_جلب_إعداد` | `perspective.View.get_config` | دالة |
| `بيرسبيكتيف_عرض_ديمينسيونس` | `perspective.View.dimensions` | دالة |
| `بيرسبيكتيف_عرض_ستشيما` | `perspective.View.schema` | دالة |
| `بيرسبيكتيف_عرض_عند_احذف` | `perspective.View.on_delete` | دالة |
| `بيرسبيكتيف_عرض_عند_احذف_2` | `perspective.View.on_remove` | دالة |
| `بيرسبيكتيف_عرض_عند_حدّث` | `perspective.View.on_update` | دالة |
| `بيرسبيكتيف_عرض_كولومن_باثس` | `perspective.View.column_paths` | دالة |
| `بيرسبيكتيف_عرض_نوم_روس` | `perspective.View.num_rows` | دالة |
| `بيرسبيكتيف_عرض_نوم_كولومنس` | `perspective.View.num_columns` | دالة |
| `بيرسبيكتيف_عرض_يكسباند` | `perspective.View.expand` | دالة |
| `بيرسبيكتيف_عرض_يكسبريسيون_ستشيما` | `perspective.View.expression_schema` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_ابلي_رتّب_فلات` | `perspective.virtual_servers.polars.apply_sort_flat` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_ابلي_رتّب_قسّم_حسب_فلات` | `perspective.virtual_servers.polars.apply_sort_split_by_flat` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_ابلي_رتّب_مجمّع` | `perspective.virtual_servers.polars.apply_sort_grouped` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_ابلي_فيلتيرس` | `perspective.virtual_servers.polars.apply_filters` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_افتراضي_اجريجات` | `perspective.virtual_servers.polars.default_aggregate` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_بارس_يكسبريسيون` | `perspective.virtual_servers.polars.parse_expression` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_بولارس_فيرتوال_سيرفير` | `perspective.virtual_servers.polars.PolarsVirtualServer` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_بولارس_فيرتوال_سيرفير_جديد_سيسيون` | `perspective.virtual_servers.polars.PolarsVirtualServer.new_session` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_بولارس_فيرتوال_سيرفير_هاندلير` | `perspective.virtual_servers.polars.PolarsVirtualServerHandler` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_بولارس_فيرتوال_سيرفير_هاندلير_تابل_حجم` | `perspective.virtual_servers.polars.PolarsVirtualServerHandler.table_size` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_بولارس_فيرتوال_سيرفير_هاندلير_تابل_ديسكريب` | `perspective.virtual_servers.polars.PolarsVirtualServerHandler.table_describe` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_بولارس_فيرتوال_سيرفير_هاندلير_تابل_ستشيما` | `perspective.virtual_servers.polars.PolarsVirtualServerHandler.table_schema` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_بولارس_فيرتوال_سيرفير_هاندلير_تابل_ماك_عرض` | `perspective.virtual_servers.polars.PolarsVirtualServerHandler.table_make_view` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_بولارس_فيرتوال_سيرفير_هاندلير_جلب_فيتوريس` | `perspective.virtual_servers.polars.PolarsVirtualServerHandler.get_features` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_بولارس_فيرتوال_سيرفير_هاندلير_جلب_هوستيد_تابليس` | `perspective.virtual_servers.polars.PolarsVirtualServerHandler.get_hosted_tables` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_بولارس_فيرتوال_سيرفير_هاندلير_عرض_احذف` | `perspective.virtual_servers.polars.PolarsVirtualServerHandler.view_delete` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_بولارس_فيرتوال_سيرفير_هاندلير_عرض_جلب_أدنى_أقصى` | `perspective.virtual_servers.polars.PolarsVirtualServerHandler.view_get_min_max` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_بولارس_فيرتوال_سيرفير_هاندلير_عرض_جلب_بيانات` | `perspective.virtual_servers.polars.PolarsVirtualServerHandler.view_get_data` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_بولارس_فيرتوال_سيرفير_هاندلير_عرض_حجم` | `perspective.virtual_servers.polars.PolarsVirtualServerHandler.view_size` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_بولارس_فيرتوال_سيرفير_هاندلير_عرض_ستشيما` | `perspective.virtual_servers.polars.PolarsVirtualServerHandler.view_schema` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_بولارس_فيرتوال_سيسيون` | `perspective.virtual_servers.polars.PolarsVirtualSession` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_بولارس_فيرتوال_سيسيون_أغلق` | `perspective.virtual_servers.polars.PolarsVirtualSession.close` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_بولارس_فيرتوال_سيسيون_هاندل_ريكويست` | `perspective.virtual_servers.polars.PolarsVirtualSession.handle_request` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_بولارس_نوع_إلى_بسب` | `perspective.virtual_servers.polars.polars_type_to_psp` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_بويلد_إجمالي` | `perspective.virtual_servers.polars.build_total` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_بويلد_رولوب` | `perspective.virtual_servers.polars.build_rollup` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_بويلد_فلات_جمّع_حسب` | `perspective.virtual_servers.polars.build_flat_group_by` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_بويلد_قسّم_حسب_إجمالي` | `perspective.virtual_servers.polars.build_split_by_total` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_بويلد_قسّم_حسب_فلات` | `perspective.virtual_servers.polars.build_split_by_flat` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_بويلد_قسّم_حسب_مجمّع` | `perspective.virtual_servers.polars.build_split_by_grouped` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_بويلد_قسّم_حسب_مجمّع_فلات` | `perspective.virtual_servers.polars.build_split_by_grouped_flat` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_جلب_بولارس_اج_يكسبر` | `perspective.virtual_servers.polars.get_polars_agg_expr` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_بولارس_كومبوت_عرض_ستشيما` | `perspective.virtual_servers.polars.compute_view_schema` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_دوكدب_دوك_DB_فيرتوال_سيرفير` | `perspective.virtual_servers.duckdb.DuckDBVirtualServer` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_دوكدب_دوك_DB_فيرتوال_سيرفير_جديد_سيسيون` | `perspective.virtual_servers.duckdb.DuckDBVirtualServer.new_session` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_دوكدب_دوك_DB_فيرتوال_سيرفير_هاندلير` | `perspective.virtual_servers.duckdb.DuckDBVirtualServerHandler` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_دوكدب_دوك_DB_فيرتوال_سيرفير_هاندلير_تابل_حجم` | `perspective.virtual_servers.duckdb.DuckDBVirtualServerHandler.table_size` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_دوكدب_دوك_DB_فيرتوال_سيرفير_هاندلير_تابل_ديسكريب` | `perspective.virtual_servers.duckdb.DuckDBVirtualServerHandler.table_describe` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_دوكدب_دوك_DB_فيرتوال_سيرفير_هاندلير_تابل_ستشيما` | `perspective.virtual_servers.duckdb.DuckDBVirtualServerHandler.table_schema` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_دوكدب_دوك_DB_فيرتوال_سيرفير_هاندلير_تابل_ماك_عرض` | `perspective.virtual_servers.duckdb.DuckDBVirtualServerHandler.table_make_view` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_دوكدب_دوك_DB_فيرتوال_سيرفير_هاندلير_تابل_ميتاداتا` | `perspective.virtual_servers.duckdb.DuckDBVirtualServerHandler.table_metadata` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_دوكدب_دوك_DB_فيرتوال_سيرفير_هاندلير_جلب_فيتوريس` | `perspective.virtual_servers.duckdb.DuckDBVirtualServerHandler.get_features` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_دوكدب_دوك_DB_فيرتوال_سيرفير_هاندلير_جلب_هوستيد_تابليس` | `perspective.virtual_servers.duckdb.DuckDBVirtualServerHandler.get_hosted_tables` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_دوكدب_دوك_DB_فيرتوال_سيرفير_هاندلير_عرض_احذف` | `perspective.virtual_servers.duckdb.DuckDBVirtualServerHandler.view_delete` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_دوكدب_دوك_DB_فيرتوال_سيرفير_هاندلير_عرض_اطوِ` | `perspective.virtual_servers.duckdb.DuckDBVirtualServerHandler.view_collapse` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_دوكدب_دوك_DB_فيرتوال_سيرفير_هاندلير_عرض_جلب_أدنى_أقصى` | `perspective.virtual_servers.duckdb.DuckDBVirtualServerHandler.view_get_min_max` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_دوكدب_دوك_DB_فيرتوال_سيرفير_هاندلير_عرض_جلب_بيانات` | `perspective.virtual_servers.duckdb.DuckDBVirtualServerHandler.view_get_data` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_دوكدب_دوك_DB_فيرتوال_سيرفير_هاندلير_عرض_حجم` | `perspective.virtual_servers.duckdb.DuckDBVirtualServerHandler.view_size` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_دوكدب_دوك_DB_فيرتوال_سيرفير_هاندلير_عرض_ضبط_ديبث` | `perspective.virtual_servers.duckdb.DuckDBVirtualServerHandler.view_set_depth` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_دوكدب_دوك_DB_فيرتوال_سيرفير_هاندلير_عرض_كولومن_حجم` | `perspective.virtual_servers.duckdb.DuckDBVirtualServerHandler.view_column_size` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_دوكدب_دوك_DB_فيرتوال_سيرفير_هاندلير_عرض_ماك_تابل` | `perspective.virtual_servers.duckdb.DuckDBVirtualServerHandler.view_make_table` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_دوكدب_دوك_DB_فيرتوال_سيرفير_هاندلير_عرض_يكسباند` | `perspective.virtual_servers.duckdb.DuckDBVirtualServerHandler.view_expand` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_دوكدب_دوك_DB_فيرتوال_سيسيون` | `perspective.virtual_servers.duckdb.DuckDBVirtualSession` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_دوكدب_دوك_DB_فيرتوال_سيسيون_أغلق` | `perspective.virtual_servers.duckdb.DuckDBVirtualSession.close` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_دوكدب_دوك_DB_فيرتوال_سيسيون_هاندل_ريكويست` | `perspective.virtual_servers.duckdb.DuckDBVirtualSession.handle_request` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_دوكدب_دوكدب_تابل_مسار` | `perspective.virtual_servers.duckdb.duckdb_table_path` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_دوكدب_دوكدب_نوع_إلى_بسب` | `perspective.virtual_servers.duckdb.duckdb_type_to_psp` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_دوكدب_شغّل_كويري` | `perspective.virtual_servers.duckdb.run_query` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_ديسكريب_فيا_ماك_عرض` | `perspective.virtual_servers.describe_via_make_view` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_سقل_تابل_ديسكريب` | `perspective.virtual_servers.sql_table_describe` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_فيرتوال_سيرفير_هاندلير` | `perspective.virtual_servers.VirtualServerHandler` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_فيرتوال_سيرفير_هاندلير_تابل_احذف` | `perspective.virtual_servers.VirtualServerHandler.table_delete` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_فيرتوال_سيرفير_هاندلير_تابل_حجم` | `perspective.virtual_servers.VirtualServerHandler.table_size` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_فيرتوال_سيرفير_هاندلير_تابل_ديسكريب` | `perspective.virtual_servers.VirtualServerHandler.table_describe` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_فيرتوال_سيرفير_هاندلير_تابل_ستشيما` | `perspective.virtual_servers.VirtualServerHandler.table_schema` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_فيرتوال_سيرفير_هاندلير_تابل_ماك_عرض` | `perspective.virtual_servers.VirtualServerHandler.table_make_view` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_فيرتوال_سيرفير_هاندلير_جلب_فيتوريس` | `perspective.virtual_servers.VirtualServerHandler.get_features` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_فيرتوال_سيرفير_هاندلير_جلب_هوستيد_تابليس` | `perspective.virtual_servers.VirtualServerHandler.get_hosted_tables` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_فيرتوال_سيرفير_هاندلير_عرض_احذف` | `perspective.virtual_servers.VirtualServerHandler.view_delete` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_فيرتوال_سيرفير_هاندلير_عرض_اطوِ` | `perspective.virtual_servers.VirtualServerHandler.view_collapse` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_فيرتوال_سيرفير_هاندلير_عرض_جلب_أدنى_أقصى` | `perspective.virtual_servers.VirtualServerHandler.view_get_min_max` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_فيرتوال_سيرفير_هاندلير_عرض_جلب_بيانات` | `perspective.virtual_servers.VirtualServerHandler.view_get_data` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_فيرتوال_سيرفير_هاندلير_عرض_حجم` | `perspective.virtual_servers.VirtualServerHandler.view_size` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_فيرتوال_سيرفير_هاندلير_عرض_ستشيما` | `perspective.virtual_servers.VirtualServerHandler.view_schema` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_فيرتوال_سيرفير_هاندلير_عرض_ضبط_ديبث` | `perspective.virtual_servers.VirtualServerHandler.view_set_depth` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_فيرتوال_سيرفير_هاندلير_عرض_يكسباند` | `perspective.virtual_servers.VirtualServerHandler.view_expand` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_كليكهاوس_شغّل_كويري` | `perspective.virtual_servers.clickhouse.run_query` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_كليكهاوس_كليكهاوس_إلى_بي` | `perspective.virtual_servers.clickhouse.clickhouse_to_py` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_كليكهاوس_كليكهاوس_فيرتوال_سيرفير` | `perspective.virtual_servers.clickhouse.ClickhouseVirtualServer` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_كليكهاوس_كليكهاوس_فيرتوال_سيرفير_جديد_سيسيون` | `perspective.virtual_servers.clickhouse.ClickhouseVirtualServer.new_session` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_كليكهاوس_كليكهاوس_فيرتوال_سيرفير_هاندلير` | `perspective.virtual_servers.clickhouse.ClickhouseVirtualServerHandler` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_كليكهاوس_كليكهاوس_فيرتوال_سيرفير_هاندلير_تابل_حجم` | `perspective.virtual_servers.clickhouse.ClickhouseVirtualServerHandler.table_size` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_كليكهاوس_كليكهاوس_فيرتوال_سيرفير_هاندلير_تابل_ديسكريب` | `perspective.virtual_servers.clickhouse.ClickhouseVirtualServerHandler.table_describe` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_كليكهاوس_كليكهاوس_فيرتوال_سيرفير_هاندلير_تابل_ستشيما` | `perspective.virtual_servers.clickhouse.ClickhouseVirtualServerHandler.table_schema` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_كليكهاوس_كليكهاوس_فيرتوال_سيرفير_هاندلير_تابل_ماك_عرض` | `perspective.virtual_servers.clickhouse.ClickhouseVirtualServerHandler.table_make_view` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_كليكهاوس_كليكهاوس_فيرتوال_سيرفير_هاندلير_تابل_ميتاداتا` | `perspective.virtual_servers.clickhouse.ClickhouseVirtualServerHandler.table_metadata` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_كليكهاوس_كليكهاوس_فيرتوال_سيرفير_هاندلير_جلب_فيتوريس` | `perspective.virtual_servers.clickhouse.ClickhouseVirtualServerHandler.get_features` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_كليكهاوس_كليكهاوس_فيرتوال_سيرفير_هاندلير_جلب_هوستيد_تابليس` | `perspective.virtual_servers.clickhouse.ClickhouseVirtualServerHandler.get_hosted_tables` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_كليكهاوس_كليكهاوس_فيرتوال_سيرفير_هاندلير_عرض_احذف` | `perspective.virtual_servers.clickhouse.ClickhouseVirtualServerHandler.view_delete` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_كليكهاوس_كليكهاوس_فيرتوال_سيرفير_هاندلير_عرض_جلب_أدنى_أقصى` | `perspective.virtual_servers.clickhouse.ClickhouseVirtualServerHandler.view_get_min_max` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_كليكهاوس_كليكهاوس_فيرتوال_سيرفير_هاندلير_عرض_جلب_بيانات` | `perspective.virtual_servers.clickhouse.ClickhouseVirtualServerHandler.view_get_data` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_كليكهاوس_كليكهاوس_فيرتوال_سيرفير_هاندلير_عرض_كولومن_حجم` | `perspective.virtual_servers.clickhouse.ClickhouseVirtualServerHandler.view_column_size` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_كليكهاوس_كليكهاوس_فيرتوال_سيسيون` | `perspective.virtual_servers.clickhouse.ClickhouseVirtualSession` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_كليكهاوس_كليكهاوس_فيرتوال_سيسيون_أغلق` | `perspective.virtual_servers.clickhouse.ClickhouseVirtualSession.close` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_كليكهاوس_كليكهاوس_فيرتوال_سيسيون_هاندل_ريكويست` | `perspective.virtual_servers.clickhouse.ClickhouseVirtualSession.handle_request` | دالة |
| `بيرسبيكتيف_فيرتوال_سيرفيرس_كليكهاوس_كليكهاوس_نوع_إلى_بسب` | `perspective.virtual_servers.clickhouse.clickhouse_type_to_psp` | دالة |
| `بيرسبيكتيف_كلينت` | `perspective.Client` | دالة |
| `بيرسبيكتيف_كلينت_احذف_هوستيد_تابليس_حدّث` | `perspective.Client.remove_hosted_tables_update` | دالة |
| `بيرسبيكتيف_كلينت_اربط` | `perspective.Client.join` | دالة |
| `بيرسبيكتيف_كلينت_افتح_تابل` | `perspective.Client.open_table` | دالة |
| `بيرسبيكتيف_كلينت_تابل` | `perspective.Client.table` | دالة |
| `بيرسبيكتيف_كلينت_تيرمينات` | `perspective.Client.terminate` | دالة |
| `بيرسبيكتيف_كلينت_جلب_اسم` | `perspective.Client.get_name` | دالة |
| `بيرسبيكتيف_كلينت_جلب_سيرفير_اسم` | `perspective.Client.get_server_name` | دالة |
| `بيرسبيكتيف_كلينت_جلب_سيرفير_ميتاداتا` | `perspective.Client.get_server_metadata` | دالة |
| `بيرسبيكتيف_كلينت_جلب_ميتاداتا` | `perspective.Client.get_metadata` | دالة |
| `بيرسبيكتيف_كلينت_جلب_هوستيد_تابل_ميتاداتا` | `perspective.Client.get_hosted_table_metadata` | دالة |
| `بيرسبيكتيف_كلينت_جلب_هوستيد_تابل_ناميس` | `perspective.Client.get_hosted_table_names` | دالة |
| `بيرسبيكتيف_كلينت_سيستيم_معلومات` | `perspective.Client.system_info` | دالة |
| `بيرسبيكتيف_كلينت_عند_هوستيد_تابليس_حدّث` | `perspective.Client.on_hosted_tables_update` | دالة |
| `بيرسبيكتيف_كلينت_فروم_سيرفير` | `perspective.Client.from_server` | دالة |
| `بيرسبيكتيف_كلينت_هاندل_ريسبونس` | `perspective.Client.handle_response` | دالة |
| `بيرسبيكتيف_هاندليرس_تورنادو_بيرسبيكتيف_تورنادو_هاندلير` | `perspective.handlers.tornado.PerspectiveTornadoHandler` | دالة |
| `بيرسبيكتيف_هاندليرس_تورنادو_بيرسبيكتيف_تورنادو_هاندلير_افتح` | `perspective.handlers.tornado.PerspectiveTornadoHandler.open` | دالة |
| `بيرسبيكتيف_هاندليرس_تورنادو_بيرسبيكتيف_تورنادو_هاندلير_تشيك_وريجين` | `perspective.handlers.tornado.PerspectiveTornadoHandler.check_origin` | دالة |
| `بيرسبيكتيف_هاندليرس_تورنادو_بيرسبيكتيف_تورنادو_هاندلير_عند_أغلق` | `perspective.handlers.tornado.PerspectiveTornadoHandler.on_close` | دالة |
| `بيرسبيكتيف_هاندليرس_تورنادو_بيرسبيكتيف_تورنادو_هاندلير_عند_ميساج` | `perspective.handlers.tornado.PerspectiveTornadoHandler.on_message` | دالة |
| `بيرسبيكتيف_هاندليرس_تورنادو_بيرسبيكتيف_تورنادو_هاندلير_ينيتياليز` | `perspective.handlers.tornado.PerspectiveTornadoHandler.initialize` | دالة |
| `بيرسبيكتيف_هاندليرس_ستارليت_بيرسبيكتيف_ستارليت_هاندلير` | `perspective.handlers.starlette.PerspectiveStarletteHandler` | دالة |
| `بيرسبيكتيف_هاندليرس_ستارليت_بيرسبيكتيف_ستارليت_هاندلير_شغّل` | `perspective.handlers.starlette.PerspectiveStarletteHandler.run` | دالة |
| `بيرسبيكتيف_هاندليرس_يوهتب_بيرسبيكتيف_يوهتب_هاندلير` | `perspective.handlers.aiohttp.PerspectiveAIOHTTPHandler` | دالة |
| `بيرسبيكتيف_هاندليرس_يوهتب_بيرسبيكتيف_يوهتب_هاندلير_شغّل` | `perspective.handlers.aiohttp.PerspectiveAIOHTTPHandler.run` | دالة |
| `بيرسبيكتيف_ويدجيت_بيرسبيكتيف_ويدجيت` | `perspective.widget.PerspectiveWidget` | دالة |
| `بيرسبيكتيف_ويدجيت_بيرسبيكتيف_ويدجيت_احذف` | `perspective.widget.PerspectiveWidget.delete` | دالة |
| `بيرسبيكتيف_ويدجيت_بيرسبيكتيف_ويدجيت_امسح` | `perspective.widget.PerspectiveWidget.clear` | دالة |
| `بيرسبيكتيف_ويدجيت_بيرسبيكتيف_ويدجيت_حدّث` | `perspective.widget.PerspectiveWidget.update` | دالة |
| `بيرسبيكتيف_ويدجيت_بيرسبيكتيف_ويدجيت_حمّل` | `perspective.widget.PerspectiveWidget.load` | دالة |
| `بيرسبيكتيف_ويدجيت_بيرسبيكتيف_ويدجيت_ريبلاك` | `perspective.widget.PerspectiveWidget.replace` | دالة |
| `بيرسبيكتيف_ويدجيت_بيرسبيكتيف_ويدجيت_هاندل_ميساج` | `perspective.widget.PerspectiveWidget.handle_message` | دالة |
| `بيرسبيكتيف_ويدجيت_ضبط_جوبيتير_هتمل_يكسبورت` | `perspective.widget.set_jupyter_html_export` | دالة |
| `بيرسبيكتيف_ويدجيت_فيوير_فيوير_بيرسبيكتيف_فيوير` | `perspective.widget.viewer.viewer.PerspectiveViewer` | دالة |
| `بيرسبيكتيف_ويدجيت_فيوير_فيوير_بيرسبيكتيف_فيوير_إلى_كوارجس` | `perspective.widget.viewer.viewer.PerspectiveViewer.to_kwargs` | دالة |
| `بيرسبيكتيف_ويدجيت_فيوير_فيوير_بيرسبيكتيف_فيوير_احذف` | `perspective.widget.viewer.viewer.PerspectiveViewer.delete` | دالة |
| `بيرسبيكتيف_ويدجيت_فيوير_فيوير_بيرسبيكتيف_فيوير_امسح` | `perspective.widget.viewer.viewer.PerspectiveViewer.clear` | دالة |
| `بيرسبيكتيف_ويدجيت_فيوير_فيوير_بيرسبيكتيف_فيوير_جديد_بروكسي_سيسيون` | `perspective.widget.viewer.viewer.PerspectiveViewer.new_proxy_session` | دالة |
| `بيرسبيكتيف_ويدجيت_فيوير_فيوير_بيرسبيكتيف_فيوير_حدّث` | `perspective.widget.viewer.viewer.PerspectiveViewer.update` | دالة |
| `بيرسبيكتيف_ويدجيت_فيوير_فيوير_بيرسبيكتيف_فيوير_حمّل` | `perspective.widget.viewer.viewer.PerspectiveViewer.load` | دالة |
| `بيرسبيكتيف_ويدجيت_فيوير_فيوير_بيرسبيكتيف_فيوير_ريبلاك` | `perspective.widget.viewer.viewer.PerspectiveViewer.replace` | دالة |
| `بيرسبيكتيف_ويدجيت_فيوير_فيوير_بيرسبيكتيف_فيوير_ريستور` | `perspective.widget.viewer.viewer.PerspectiveViewer.restore` | دالة |
| `بيرسبيكتيف_ويدجيت_فيوير_فيوير_بيرسبيكتيف_فيوير_ريسيت` | `perspective.widget.viewer.viewer.PerspectiveViewer.reset` | دالة |
| `بيرسبيكتيف_ويدجيت_فيوير_فيوير_بيرسبيكتيف_فيوير_ساف` | `perspective.widget.viewer.viewer.PerspectiveViewer.save` | دالة |
| `بيرسبيكتيف_ويدجيت_فيوير_فيوير_بيرسبيكتيف_فيوير_هل_اسينك` | `perspective.widget.viewer.viewer.PerspectiveViewer.is_async` | دالة |
| `بيرسبيكتيف_ويدجيت_فيوير_فيوير_تريتليتس_بيرسبيكتيف_تريتليتس` | `perspective.widget.viewer.viewer_traitlets.PerspectiveTraitlets` | دالة |
