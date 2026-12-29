Last updated: 2026-12-02

# مكتبة testfixtures للغة APL

أدوات مساعدة للاختبارات. كلمات عربية للغة APL تلف حزمة Python الحقيقية `testfixtures`.

## التثبيت

```
عمار مكتبة تحميل testfixtures
```

أو من داخل مشروعك:

```apl
استورد testfixtures
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `testfixtures`، فلازم تكون متسطبة:

```
pip install testfixtures
```

## الكلمات اللي بتضيفها

**226 عنصراً عربياً** (الدوال: 213، الثوابت: 13).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `تست_فيكستشرز_اوتبوتكابتور_اوتبوت_كابتور` | `testfixtures.outputcapture.OutputCapture` | دالة |
| `تست_فيكستشرز_اوتبوتكابتور_اوتبوت_كابتور_ديسابل` | `testfixtures.outputcapture.OutputCapture.disable` | دالة |
| `تست_فيكستشرز_اوتبوتكابتور_اوتبوت_كابتور_كومبار` | `testfixtures.outputcapture.OutputCapture.compare` | دالة |
| `تست_فيكستشرز_اوتبوتكابتور_اوتبوت_كابتور_ينابل` | `testfixtures.outputcapture.OutputCapture.enable` | دالة |
| `تست_فيكستشرز_بانداس_كومبار_داتافرام` | `testfixtures.pandas.compare_dataframe` | دالة |
| `تست_فيكستشرز_بوبين_باسثراوغ` | `testfixtures.popen.Passthrough` | دالة |
| `تست_فيكستشرز_بوبين_باسثراوغ_بوبين_ينستانك` | `testfixtures.popen.PassthroughPopenInstance` | دالة |
| `تست_فيكستشرز_بوبين_باسثراوغ_بوبين_ينستانك_انتظار` | `testfixtures.popen.PassthroughPopenInstance.wait` | دالة |
| `تست_فيكستشرز_بوبين_باسثراوغ_بوبين_ينستانك_بول` | `testfixtures.popen.PassthroughPopenInstance.poll` | دالة |
| `تست_فيكستشرز_بوبين_باسثراوغ_بوبين_ينستانك_تيرمينات` | `testfixtures.popen.PassthroughPopenInstance.terminate` | دالة |
| `تست_فيكستشرز_بوبين_باسثراوغ_بوبين_ينستانك_سيند_سيجنال` | `testfixtures.popen.PassthroughPopenInstance.send_signal` | دالة |
| `تست_فيكستشرز_بوبين_باسثراوغ_بوبين_ينستانك_كومونيكات` | `testfixtures.popen.PassthroughPopenInstance.communicate` | دالة |
| `تست_فيكستشرز_بوبين_باسثراوغ_بوبين_ينستانك_كيل` | `testfixtures.popen.PassthroughPopenInstance.kill` | دالة |
| `تست_فيكستشرز_بوبين_بوبين_بيهافياور` | `testfixtures.popen.PopenBehaviour` | دالة |
| `تست_فيكستشرز_بوبين_ريسيس` | `testfixtures.popen.Raises` | دالة |
| `تست_فيكستشرز_بوبين_ريكورد` | `testfixtures.popen.record` | دالة |
| `تست_فيكستشرز_بوبين_شيل_اربط` | `testfixtures.popen.shell_join` | دالة |
| `تست_فيكستشرز_بوبين_كالابل_بيهافياور` | `testfixtures.popen.CallableBehaviour` | دالة |
| `تست_فيكستشرز_بوبين_موك_بوبين` | `testfixtures.popen.MockPopen` | دالة |
| `تست_فيكستشرز_بوبين_موك_بوبين_ضبط_افتراضي` | `testfixtures.popen.MockPopen.set_default` | دالة |
| `تست_فيكستشرز_بوبين_موك_بوبين_ضبط_كوماند` | `testfixtures.popen.MockPopen.set_command` | دالة |
| `تست_فيكستشرز_بوبين_موك_بوبين_ينستانك` | `testfixtures.popen.MockPopenInstance` | دالة |
| `تست_فيكستشرز_بوبين_موك_بوبين_ينستانك_انتظار` | `testfixtures.popen.MockPopenInstance.wait` | دالة |
| `تست_فيكستشرز_بوبين_موك_بوبين_ينستانك_بول` | `testfixtures.popen.MockPopenInstance.poll` | دالة |
| `تست_فيكستشرز_بوبين_موك_بوبين_ينستانك_تيرمينات` | `testfixtures.popen.MockPopenInstance.terminate` | دالة |
| `تست_فيكستشرز_بوبين_موك_بوبين_ينستانك_سيند_سيجنال` | `testfixtures.popen.MockPopenInstance.send_signal` | دالة |
| `تست_فيكستشرز_بوبين_موك_بوبين_ينستانك_كومونيكات` | `testfixtures.popen.MockPopenInstance.communicate` | دالة |
| `تست_فيكستشرز_بوبين_موك_بوبين_ينستانك_كيل` | `testfixtures.popen.MockPopenInstance.kill` | دالة |
| `تست_فيكستشرز_بيدانتيك_كومبار_باسيموديل` | `testfixtures.pydantic.compare_basemodel` | دالة |
| `تست_فيكستشرز_تاريخ_ووقت_كويوي` | `testfixtures.datetime.Queue` | دالة |
| `تست_فيكستشرز_تاريخ_ووقت_كويوي_ادفانك_التالي` | `testfixtures.datetime.Queue.advance_next` | دالة |
| `تست_فيكستشرز_تاريخ_ووقت_كويوي_التالي` | `testfixtures.datetime.Queue.next` | دالة |
| `تست_فيكستشرز_تاريخ_ووقت_موك_تاريخ` | `testfixtures.datetime.MockDate` | دالة |
| `تست_فيكستشرز_تاريخ_ووقت_موك_تاريخ_2` | `testfixtures.datetime.mock_date` | دالة |
| `تست_فيكستشرز_تاريخ_ووقت_موك_تاريخ_أضف` | `testfixtures.datetime.MockDate.add` | دالة |
| `تست_فيكستشرز_تاريخ_ووقت_موك_تاريخ_تودي` | `testfixtures.datetime.MockDate.today` | دالة |
| `تست_فيكستشرز_تاريخ_ووقت_موك_تاريخ_تيك` | `testfixtures.datetime.MockDate.tick` | دالة |
| `تست_فيكستشرز_تاريخ_ووقت_موك_تاريخ_ضبط` | `testfixtures.datetime.MockDate.set` | دالة |
| `تست_فيكستشرز_تاريخ_ووقت_موك_تاريخ_وقت` | `testfixtures.datetime.MockDateTime` | دالة |
| `تست_فيكستشرز_تاريخ_ووقت_موك_تاريخ_وقت_أضف` | `testfixtures.datetime.MockDateTime.add` | دالة |
| `تست_فيكستشرز_تاريخ_ووقت_موك_تاريخ_وقت_تاريخ` | `testfixtures.datetime.MockDateTime.date` | دالة |
| `تست_فيكستشرز_تاريخ_ووقت_موك_تاريخ_وقت_تيك` | `testfixtures.datetime.MockDateTime.tick` | دالة |
| `تست_فيكستشرز_تاريخ_ووقت_موك_تاريخ_وقت_ضبط` | `testfixtures.datetime.MockDateTime.set` | دالة |
| `تست_فيكستشرز_تاريخ_ووقت_موك_تاريخ_وقت_نو` | `testfixtures.datetime.MockDateTime.now` | دالة |
| `تست_فيكستشرز_تاريخ_ووقت_موك_تاريخ_وقت_وتكنو` | `testfixtures.datetime.MockDateTime.utcnow` | دالة |
| `تست_فيكستشرز_تاريخ_ووقت_موك_تاريخ_ووقت` | `testfixtures.datetime.mock_datetime` | دالة |
| `تست_فيكستشرز_تاريخ_ووقت_موك_فاكتوري` | `testfixtures.datetime.mock_factory` | دالة |
| `تست_فيكستشرز_تاريخ_ووقت_موك_وقت` | `testfixtures.datetime.MockTime` | دالة |
| `تست_فيكستشرز_تاريخ_ووقت_موك_وقت_2` | `testfixtures.datetime.mock_time` | دالة |
| `تست_فيكستشرز_تاريخ_ووقت_موك_وقت_أضف` | `testfixtures.datetime.MockTime.add` | دالة |
| `تست_فيكستشرز_تاريخ_ووقت_موك_وقت_تيك` | `testfixtures.datetime.MockTime.tick` | دالة |
| `تست_فيكستشرز_تاريخ_ووقت_موك_وقت_ضبط` | `testfixtures.datetime.MockTime.set` | دالة |
| `تست_فيكستشرز_تاريخ_ووقت_موك_وقت_فاكتوري` | `testfixtures.datetime.MockTimeFactory` | دالة |
| `تست_فيكستشرز_تاريخ_ووقت_موكيد_كورينت` | `testfixtures.datetime.MockedCurrent` | دالة |
| `تست_فيكستشرز_تاريخ_ووقت_موكيد_كورينت_أضف` | `testfixtures.datetime.MockedCurrent.add` | دالة |
| `تست_فيكستشرز_تاريخ_ووقت_موكيد_كورينت_تيك` | `testfixtures.datetime.MockedCurrent.tick` | دالة |
| `تست_فيكستشرز_تاريخ_ووقت_موكيد_كورينت_ضبط` | `testfixtures.datetime.MockedCurrent.set` | دالة |
| `تست_فيكستشرز_تيمبديريكتوري_تيمب_دير` | `testfixtures.tempdirectory.TempDir` | دالة |
| `تست_فيكستشرز_تيمبديريكتوري_تيمب_دير_اكتب` | `testfixtures.tempdirectory.TempDir.write` | دالة |
| `تست_فيكستشرز_تيمبديريكتوري_تيمب_دير_فرّغ` | `testfixtures.tempdirectory.TempDir.dump` | دالة |
| `تست_فيكستشرز_تيمبديريكتوري_تيمب_دير_كلون` | `testfixtures.tempdirectory.TempDir.clone` | دالة |
| `تست_فيكستشرز_تيمبديريكتوري_تيمب_دير_ماكيدير` | `testfixtures.tempdirectory.TempDir.makedir` | دالة |
| `تست_فيكستشرز_تيمبديريكتوري_تيمب_ديريكتوري` | `testfixtures.tempdirectory.TempDirectory` | دالة |
| `تست_فيكستشرز_تيمبديريكتوري_تيمب_ديريكتوري_اكتب` | `testfixtures.tempdirectory.TempDirectory.write` | دالة |
| `تست_فيكستشرز_تيمبديريكتوري_تيمب_ديريكتوري_فرّغ` | `testfixtures.tempdirectory.TempDirectory.dump` | دالة |
| `تست_فيكستشرز_تيمبديريكتوري_تيمب_ديريكتوري_كلون` | `testfixtures.tempdirectory.TempDirectory.clone` | دالة |
| `تست_فيكستشرز_تيمبديريكتوري_تيمب_ديريكتوري_ماكيدير` | `testfixtures.tempdirectory.TempDirectory.makedir` | دالة |
| `تست_فيكستشرز_تيمبديريكتوري_تيمبدير` | `testfixtures.tempdirectory.tempdir` | دالة |
| `تست_فيكستشرز_رمتري_رمتري` | `testfixtures.rmtree.rmtree` | دالة |
| `تست_فيكستشرز_سينجليتون` | `testfixtures.singleton` | دالة |
| `تست_فيكستشرز_شاولدريس_شاولد_اسيرت` | `testfixtures.shouldraise.ShouldAssert` | دالة |
| `تست_فيكستشرز_شاولدريس_شاولد_ريس` | `testfixtures.shouldraise.ShouldRaise` | دالة |
| `تست_فيكستشرز_شاولدريس_شاولد_ريس_2` | `testfixtures.shouldraise.should_raise` | دالة |
| `تست_فيكستشرز_شاولدريس_نو_استثناء` | `testfixtures.shouldraise.NoException` | دالة |
| `تست_فيكستشرز_شاولدوارن_شاولد_نوت_وارن` | `testfixtures.shouldwarn.ShouldNotWarn` | دالة |
| `تست_فيكستشرز_شاولدوارن_شاولد_وارن` | `testfixtures.shouldwarn.ShouldWarn` | دالة |
| `تست_فيكستشرز_فورماتس_JSON_فورمات` | `testfixtures.formats.JSONFormat` | دالة |
| `تست_فيكستشرز_فورماتس_JSON_فورمات_بارس` | `testfixtures.formats.JSONFormat.parse` | دالة |
| `تست_فيكستشرز_فورماتس_JSON_فورمات_ريندير` | `testfixtures.formats.JSONFormat.render` | دالة |
| `تست_فيكستشرز_فورماتس_TOML_فورمات` | `testfixtures.formats.TOMLFormat` | دالة |
| `تست_فيكستشرز_فورماتس_TOML_فورمات_بارس` | `testfixtures.formats.TOMLFormat.parse` | دالة |
| `تست_فيكستشرز_فورماتس_TOML_فورمات_ريندير` | `testfixtures.formats.TOMLFormat.render` | دالة |
| `تست_فيكستشرز_فورماتس_YAML_فورمات` | `testfixtures.formats.YAMLFormat` | دالة |
| `تست_فيكستشرز_فورماتس_YAML_فورمات_بارس` | `testfixtures.formats.YAMLFormat.parse` | دالة |
| `تست_فيكستشرز_فورماتس_YAML_فورمات_ريندير` | `testfixtures.formats.YAMLFormat.render` | دالة |
| `تست_فيكستشرز_فورماتس_فورمات` | `testfixtures.formats.Format` | دالة |
| `تست_فيكستشرز_فورماتس_فورمات_بارس` | `testfixtures.formats.Format.parse` | دالة |
| `تست_فيكستشرز_فورماتس_فورمات_ريندير` | `testfixtures.formats.Format.render` | دالة |
| `تست_فيكستشرز_كوماند_تشيك_اوتبوت` | `testfixtures.command.check_output` | دالة |
| `تست_فيكستشرز_كوماند_تشيك_تسجيل` | `testfixtures.command.check_logging` | دالة |
| `تست_فيكستشرز_كوماند_تشيك_ريتورن_كود` | `testfixtures.command.check_return_code` | دالة |
| `تست_فيكستشرز_كوماند_تشيك_موك_كالس` | `testfixtures.command.check_mock_calls` | دالة |
| `تست_فيكستشرز_كوماند_تشيك_نتيجة` | `testfixtures.command.CheckResult` | دالة |
| `تست_فيكستشرز_كوماند_شغّل` | `testfixtures.command.Run` | دالة |
| `تست_فيكستشرز_كوماند_شغّل_تشيك` | `testfixtures.command.Run.check` | دالة |
| `تست_فيكستشرز_كوماند_كوماند` | `testfixtures.command.Command` | دالة |
| `تست_فيكستشرز_كوماند_كوماند_شغّل` | `testfixtures.command.Command.run` | دالة |
| `تست_فيكستشرز_كوماند_مجرد_شغّل` | `testfixtures.command.AbstractRun` | دالة |
| `تست_فيكستشرز_كوماند_مجرد_شغّل_برودوك` | `testfixtures.command.AbstractRun.produce` | دالة |
| `تست_فيكستشرز_كوماند_مجرد_شغّل_تشيك_اوتبوت` | `testfixtures.command.AbstractRun.check_output` | دالة |
| `تست_فيكستشرز_كوماند_مجرد_شغّل_تشيك_تسجيل` | `testfixtures.command.AbstractRun.check_logging` | دالة |
| `تست_فيكستشرز_كوماند_مجرد_شغّل_تشيك_ريتورن_كود` | `testfixtures.command.AbstractRun.check_return_code` | دالة |
| `تست_فيكستشرز_كوماند_مجرد_شغّل_تشيك_ريسولتس` | `testfixtures.command.AbstractRun.check_results` | دالة |
| `تست_فيكستشرز_كوماند_مجرد_شغّل_تشيك_موك_كالس` | `testfixtures.command.AbstractRun.check_mock_calls` | دالة |
| `تست_فيكستشرز_كوماند_مجرد_شغّل_سيتوب_اوتبوت` | `testfixtures.command.AbstractRun.setup_output` | دالة |
| `تست_فيكستشرز_كوماند_مجرد_شغّل_سيتوب_تسجيل` | `testfixtures.command.AbstractRun.setup_logging` | دالة |
| `تست_فيكستشرز_كوماند_مجرد_شغّل_سيتوب_موكس` | `testfixtures.command.AbstractRun.setup_mocks` | دالة |
| `تست_فيكستشرز_كومباريرس_الريدي_سين` | `testfixtures.comparers.AlreadySeen` | دالة |
| `تست_فيكستشرز_كومباريرس_ديف` | `testfixtures.comparers.diff` | دالة |
| `تست_فيكستشرز_كومباريرس_ساف_بفورمات` | `testfixtures.comparers.safe_pformat` | دالة |
| `تست_فيكستشرز_كومباريرس_ساف_ريبر` | `testfixtures.comparers.safe_repr` | دالة |
| `تست_فيكستشرز_كومباريرس_ستريب_بلانك_أسطر` | `testfixtures.comparers.strip_blank_lines` | دالة |
| `تست_فيكستشرز_كومباريرس_قسّم_ريبر` | `testfixtures.comparers.split_repr` | دالة |
| `تست_فيكستشرز_كومباريرس_كومبار_اتريبوت_مابينج` | `testfixtures.comparers.compare_attribute_mapping` | دالة |
| `تست_فيكستشرز_كومباريرس_كومبار_استثناء` | `testfixtures.comparers.compare_exception` | دالة |
| `تست_فيكستشرز_كومباريرس_كومبار_استثناء_جمّع` | `testfixtures.comparers.compare_exception_group` | دالة |
| `تست_فيكستشرز_كومباريرس_كومبار_استدعاء` | `testfixtures.comparers.compare_call` | دالة |
| `تست_فيكستشرز_كومباريرس_كومبار_بارتيال` | `testfixtures.comparers.compare_partial` | دالة |
| `تست_فيكستشرز_كومباريرس_كومبار_بايتات` | `testfixtures.comparers.compare_bytes` | دالة |
| `تست_فيكستشرز_كومباريرس_كومبار_تسلسل` | `testfixtures.comparers.compare_sequence` | دالة |
| `تست_فيكستشرز_كومباريرس_كومبار_جينيراتور` | `testfixtures.comparers.compare_generator` | دالة |
| `تست_فيكستشرز_كومباريرس_كومبار_سيمبل` | `testfixtures.comparers.compare_simple` | دالة |
| `تست_فيكستشرز_كومباريرس_كومبار_صف` | `testfixtures.comparers.compare_tuple` | دالة |
| `تست_فيكستشرز_كومباريرس_كومبار_ضبط` | `testfixtures.comparers.compare_set` | دالة |
| `تست_فيكستشرز_كومباريرس_كومبار_قاموس` | `testfixtures.comparers.compare_dict` | دالة |
| `تست_فيكستشرز_كومباريرس_كومبار_مابينج` | `testfixtures.comparers.compare_mapping` | دالة |
| `تست_فيكستشرز_كومباريرس_كومبار_مسار` | `testfixtures.comparers.compare_path` | دالة |
| `تست_فيكستشرز_كومباريرس_كومبار_نص` | `testfixtures.comparers.compare_text` | دالة |
| `تست_فيكستشرز_كومباريرس_كومبار_وبجيكت` | `testfixtures.comparers.compare_object` | دالة |
| `تست_فيكستشرز_كومباريرس_كومبار_ويث_فولد` | `testfixtures.comparers.compare_with_fold` | دالة |
| `تست_فيكستشرز_كومباريرس_كومبار_ويث_نوع` | `testfixtures.comparers.compare_with_type` | دالة |
| `تست_فيكستشرز_كومباريرس_مرتب_حسب_ريبر` | `testfixtures.comparers.sorted_by_repr` | دالة |
| `تست_فيكستشرز_كومباريرس_ميرج_يجنوريد_اتريبوتيس` | `testfixtures.comparers.merge_ignored_attributes` | دالة |
| `تست_فيكستشرز_كومباريسون_بيرموتاتيون` | `testfixtures.comparison.Permutation` | دالة |
| `تست_فيكستشرز_كومباريسون_تسلسل` | `testfixtures.comparison.sequence` | دالة |
| `تست_فيكستشرز_كومباريسون_تسلسل_كومباريسون` | `testfixtures.comparison.SequenceComparison` | دالة |
| `تست_فيكستشرز_كومباريسون_راوند_كومباريسون` | `testfixtures.comparison.RoundComparison` | دالة |
| `تست_فيكستشرز_كومباريسون_ريبر_كومباريسون` | `testfixtures.comparison.ReprComparison` | دالة |
| `تست_فيكستشرز_كومباريسون_ريبر_كومباريسون_ريندير` | `testfixtures.comparison.ReprComparison.render` | دالة |
| `تست_فيكستشرز_كومباريسون_ريبر_ليك` | `testfixtures.comparison.repr_like` | دالة |
| `تست_فيكستشرز_كومباريسون_رينديرينج_كومباريسون` | `testfixtures.comparison.RenderingComparison` | دالة |
| `تست_فيكستشرز_كومباريسون_رينديرينج_كومباريسون_ريندير` | `testfixtures.comparison.RenderingComparison.render` | دالة |
| `تست_فيكستشرز_كومباريسون_ستاتيفول_كومباريسون` | `testfixtures.comparison.StatefulComparison` | دالة |
| `تست_فيكستشرز_كومباريسون_ستاتيفول_كومباريسون_اسم` | `testfixtures.comparison.StatefulComparison.name` | دالة |
| `تست_فيكستشرز_كومباريسون_ستاتيفول_كومباريسون_بودي` | `testfixtures.comparison.StatefulComparison.body` | دالة |
| `تست_فيكستشرز_كومباريسون_سوبسيت` | `testfixtures.comparison.Subset` | دالة |
| `تست_فيكستشرز_كومباريسون_كومباريسون` | `testfixtures.comparison.Comparison` | دالة |
| `تست_فيكستشرز_كومباريسون_كومباريسون_اسم` | `testfixtures.comparison.Comparison.name` | دالة |
| `تست_فيكستشرز_كومباريسون_كومباريسون_بودي` | `testfixtures.comparison.Comparison.body` | دالة |
| `تست_فيكستشرز_كومباريسون_ليك` | `testfixtures.comparison.like` | دالة |
| `تست_فيكستشرز_كومباريسون_مابينج` | `testfixtures.comparison.mapping` | دالة |
| `تست_فيكستشرز_كومباريسون_مابينج_كومباريسون` | `testfixtures.comparison.MappingComparison` | دالة |
| `تست_فيكستشرز_كومباريسون_مابينج_كومباريسون_بودي` | `testfixtures.comparison.MappingComparison.body` | دالة |
| `تست_فيكستشرز_كومباريسون_مدى_كومباريسون` | `testfixtures.comparison.RangeComparison` | دالة |
| `تست_فيكستشرز_كومباريسون_نص_كومباريسون` | `testfixtures.comparison.StrComparison` | دالة |
| `تست_فيكستشرز_كومباريسون_نص_كومباريسون_2` | `testfixtures.comparison.TextComparison` | دالة |
| `تست_فيكستشرز_كومباريسون_نص_ليك` | `testfixtures.comparison.str_like` | دالة |
| `تست_فيكستشرز_كومباريسون_ونورديريد` | `testfixtures.comparison.unordered` | دالة |
| `تست_فيكستشرز_كومباريسون_يحتوي` | `testfixtures.comparison.contains` | دالة |
| `تست_فيكستشرز_كومبارينج_ريجيستري` | `testfixtures.comparing.Registry` | دالة |
| `تست_فيكستشرز_كومبارينج_ريجيستري_2` | `testfixtures.comparing.registry` | دالة |
| `تست_فيكستشرز_كومبارينج_ريجيستري_انسخ` | `testfixtures.comparing.Registry.copy` | دالة |
| `تست_فيكستشرز_كومبارينج_ريجيستري_لوكوب` | `testfixtures.comparing.Registry.lookup` | دالة |
| `تست_فيكستشرز_كومبارينج_ريجيستري_وفيرلي_ويث` | `testfixtures.comparing.Registry.overlay_with` | دالة |
| `تست_فيكستشرز_كومبارينج_ريجيستري_ونينستال` | `testfixtures.comparing.Registry.uninstall` | دالة |
| `تست_فيكستشرز_كومبارينج_ريجيستري_ينستال` | `testfixtures.comparing.Registry.install` | دالة |
| `تست_فيكستشرز_كومبارينج_ريجيستري_ينيتيال` | `testfixtures.comparing.Registry.initial` | دالة |
| `تست_فيكستشرز_كومبارينج_ريجيستير` | `testfixtures.comparing.register` | دالة |
| `تست_فيكستشرز_كومبارينج_كومبار` | `testfixtures.comparing.compare` | دالة |
| `تست_فيكستشرز_كومبارينج_كومبار_كونتيكست` | `testfixtures.comparing.CompareContext` | دالة |
| `تست_فيكستشرز_كومبارينج_كومبار_كونتيكست_استدعاء` | `testfixtures.comparing.CompareContext.call` | دالة |
| `تست_فيكستشرز_كومبارينج_كومبار_كونتيكست_ديفيرينت` | `testfixtures.comparing.CompareContext.different` | دالة |
| `تست_فيكستشرز_كومبارينج_كومبار_كونتيكست_كواليفيد_يكوالس` | `testfixtures.comparing.CompareContext.qualified_equals` | دالة |
| `تست_فيكستشرز_كومبارينج_كومبار_كونتيكست_لابيل` | `testfixtures.comparing.CompareContext.label` | دالة |
| `تست_فيكستشرز_كومبارينج_كومبار_كونتيكست_يكستراكت_ارجس` | `testfixtures.comparing.CompareContext.extract_args` | دالة |
| `تست_فيكستشرز_لوجكابتور_بويلد_اكتوال_يكستراكتور` | `testfixtures.logcapture.build_actual_extractor` | دالة |
| `تست_فيكستشرز_لوجكابتور_تسجيل_ساورك` | `testfixtures.logcapture.LoggingSource` | دالة |
| `تست_فيكستشرز_لوجكابتور_تسجيل_ساورك_ونينستال` | `testfixtures.logcapture.LoggingSource.uninstall` | دالة |
| `تست_فيكستشرز_لوجكابتور_تسجيل_ساورك_يكستراكت_فيلد` | `testfixtures.logcapture.LoggingSource.extract_field` | دالة |
| `تست_فيكستشرز_لوجكابتور_تسجيل_ساورك_ينستال` | `testfixtures.logcapture.LoggingSource.install` | دالة |
| `تست_فيكستشرز_لوجكابتور_تسجيل_هاندلير` | `testfixtures.logcapture.LoggingHandler` | دالة |
| `تست_فيكستشرز_لوجكابتور_تسجيل_هاندلير_أغلق` | `testfixtures.logcapture.LoggingHandler.close` | دالة |
| `تست_فيكستشرز_لوجكابتور_تسجيل_هاندلير_يميت` | `testfixtures.logcapture.LoggingHandler.emit` | دالة |
| `تست_فيكستشرز_لوجكابتور_سجل_كابتور` | `testfixtures.logcapture.LogCapture` | دالة |
| `تست_فيكستشرز_لوجكابتور_سجل_كابتور_2` | `testfixtures.logcapture.log_capture` | دالة |
| `تست_فيكستشرز_لوجكابتور_سجل_كابتور_اتيكسيت` | `testfixtures.logcapture.LogCapture.atexit` | دالة |
| `تست_فيكستشرز_لوجكابتور_سجل_كابتور_اكتوال` | `testfixtures.logcapture.LogCapture.actual` | دالة |
| `تست_فيكستشرز_لوجكابتور_سجل_كابتور_امسح` | `testfixtures.logcapture.LogCapture.clear` | دالة |
| `تست_فيكستشرز_لوجكابتور_سجل_كابتور_تشيك` | `testfixtures.logcapture.LogCapture.check` | دالة |
| `تست_فيكستشرز_لوجكابتور_سجل_كابتور_تشيك_استثناء_نص` | `testfixtures.logcapture.LogCapture.check_exception_str` | دالة |
| `تست_فيكستشرز_لوجكابتور_سجل_كابتور_تشيك_بريسينت` | `testfixtures.logcapture.LogCapture.check_present` | دالة |
| `تست_فيكستشرز_لوجكابتور_سجل_كابتور_تشيك_يمبتي` | `testfixtures.logcapture.LogCapture.check_empty` | دالة |
| `تست_فيكستشرز_لوجكابتور_سجل_كابتور_ديسابليد` | `testfixtures.logcapture.LogCapture.disabled` | دالة |
| `تست_فيكستشرز_لوجكابتور_سجل_كابتور_ريس_أول_استثناء` | `testfixtures.logcapture.LogCapture.raise_first_exception` | دالة |
| `تست_فيكستشرز_لوجكابتور_سجل_كابتور_فور_مزخرف` | `testfixtures.logcapture.LogCaptureForDecorator` | دالة |
| `تست_فيكستشرز_لوجكابتور_سجل_كابتور_فور_مزخرف_ينستال` | `testfixtures.logcapture.LogCaptureForDecorator.install` | دالة |
| `تست_فيكستشرز_لوجكابتور_سجل_كابتور_مارك_كل_تشيكيد` | `testfixtures.logcapture.LogCapture.mark_all_checked` | دالة |
| `تست_فيكستشرز_لوجكابتور_سجل_كابتور_ونينستال` | `testfixtures.logcapture.LogCapture.uninstall` | دالة |
| `تست_فيكستشرز_لوجكابتور_سجل_كابتور_ونينستال_كل` | `testfixtures.logcapture.LogCapture.uninstall_all` | دالة |
| `تست_فيكستشرز_لوجكابتور_سجل_كابتور_ينستال` | `testfixtures.logcapture.LogCapture.install` | دالة |
| `تست_فيكستشرز_لوجكابتور_سجل_كابتور_ينسور_تشيكيد` | `testfixtures.logcapture.LogCapture.ensure_checked` | دالة |
| `تست_فيكستشرز_لوجكابتور_كابتور_ساورك` | `testfixtures.logcapture.CaptureSource` | دالة |
| `تست_فيكستشرز_لوجكابتور_كابتور_ساورك_ونينستال` | `testfixtures.logcapture.CaptureSource.uninstall` | دالة |
| `تست_فيكستشرز_لوجكابتور_كابتور_ساورك_ينستال` | `testfixtures.logcapture.CaptureSource.install` | دالة |
| `تست_فيكستشرز_لوجكابتور_ينتري` | `testfixtures.logcapture.Entry` | دالة |
| `تست_فيكستشرز_موك_موك_استدعاء` | `testfixtures.mock.MockCall` | دالة |
| `تست_فيكستشرز_نومبي_كومبار_ماسكيد_اري` | `testfixtures.numpy.compare_masked_array` | دالة |
| `تست_فيكستشرز_نومبي_كومبار_نداري` | `testfixtures.numpy.compare_ndarray` | دالة |
| `تست_فيكستشرز_وتيلس_جينيراتور` | `testfixtures.utils.generator` | دالة |
| `تست_فيكستشرز_وتيلس_مدّد_دوكسترينج` | `testfixtures.utils.extend_docstring` | دالة |
| `تست_فيكستشرز_وتيلس_وراب` | `testfixtures.utils.wrap` | دالة |
| `تست_فيكستشرز_وتيلس_ورابينج` | `testfixtures.utils.Wrapping` | دالة |
| `تست_فيكستشرز_وتيلس_يندينت` | `testfixtures.utils.indent` | دالة |
| `تست_فيكستشرز_بانداس_TYPE_تشيكينج` | `testfixtures.pandas.TYPE_CHECKING` | ثابت |
| `تست_فيكستشرز_بوبين_PIPE` | `testfixtures.popen.PIPE` | ثابت |
| `تست_فيكستشرز_بوبين_ستداوت` | `testfixtures.popen.STDOUT` | ثابت |
| `تست_فيكستشرز_بيدانتيك_TYPE_تشيكينج` | `testfixtures.pydantic.TYPE_CHECKING` | ثابت |
| `تست_فيكستشرز_كومبات_PY_312_PLUS` | `testfixtures.compat.PY_312_PLUS` | ثابت |
| `تست_فيكستشرز_كومبات_PY_313_PLUS` | `testfixtures.compat.PY_313_PLUS` | ثابت |
| `تست_فيكستشرز_كومبات_PY_315_PLUS` | `testfixtures.compat.PY_315_PLUS` | ثابت |
| `تست_فيكستشرز_كومباريرس_TYPE_تشيكينج` | `testfixtures.comparers.TYPE_CHECKING` | ثابت |
| `تست_فيكستشرز_موك_صفّي_DIR` | `testfixtures.mock.FILTER_DIR` | ثابت |
| `تست_فيكستشرز_نومبي_ATOL` | `testfixtures.numpy.ATOL` | ثابت |
| `تست_فيكستشرز_نومبي_RTOL` | `testfixtures.numpy.RTOL` | ثابت |
| `تست_فيكستشرز_نومبي_TYPE_تشيكينج` | `testfixtures.numpy.TYPE_CHECKING` | ثابت |
| `تست_فيكستشرز_نومبي_ينيكساكت_KINDS` | `testfixtures.numpy.INEXACT_KINDS` | ثابت |
