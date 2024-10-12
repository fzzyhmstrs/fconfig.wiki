Almost everything related to Fzzy Config is automatically translatable or otherwise able to be notated. Translation is not strictly *required*, but strongly recommended for a better user experience.

## Concept
Translation in Fzzy Config is driven by the [Translatable](https://fzzyhmstrs.github.io/fconfig/-fzzy%20-config/me.fzzyhmstrs.fzzy_config.util/-translatable/index.html) interface or the [@Translation](https://github.com/fzzyhmstrs/fconfig/wiki/Annotations#translation-) annotation.

### Translatable
Translation in most places in Fzzy Config is a matched pair of keys:
* Translation: `my_mod.my_config.my_section.myField`
* Description: `my_mod.my_config.my_section.myField.desc`

The following pieces and parts automatically support these pairs:
* [[Validation]] (including automatic validation of "plain" values)
* Config classes
* Config sections

So almost every piece of your config will automatically support translation and tooltips! If there is something in your config that isn't getting captured, simply implement `Translatable` on that escapee.

### @Translation
If you want to override the default translation key system, or provide a translation and description for something without implementing Translatable, you can use the `@Translation` annotation. This annotation provides a prefix that the annotated field name is appended to. See the annotations article for details.

This annotation can be very useful for repeating parts. If you have a config object, lets say an entity attributes "chunk", that repeats many times in a config. Normally you would have to provide a translation for every individual setting based on the total classpath. That would get annoying fast. @Translation allows you to define one lang prefix that is common for all instances of the annotated field.

## Fallbacks
If not provided with fallbacks, Fzzy Config will do it's best to provide stand-ins where possible.
* Fields will use the Capitalized and split-by-word version of the field name: `myValidatedField` to `My Validated Field`
* Sections will similarly fall back to the field the section is stored in.
* Configs will fall back to their simple Class name split by words: `ItemsConfig` to `Items Config`
* Descriptions are blank by default, to prevent meaningless tooltips
* If a field is annotated with `@Comment` or `@TomlComment`, it will be used as the tooltip description if no translation is found

## Example
```kotlin
//fields and sections have lang keys based on their "location" in the Config class graph.
//Lang key composition is as follows
//1. the namespace of the config id: (my_mod)
//2. the path of the config id: (my_mod.my_config)
//3. any parent ConfigSection field names as declared in-code: (my_mod.my_config.subSection)
//4. the setting field name as declared in-code: (my_mod.my_config.subSection.fieldName)
val fieldLang = """
{
  "_comment1": "the lang for an example 'fieldName' setting in a config inside section 'subSection'",
  "my_mod.my_config.subSection.fieldName": "Very Important Setting",
  "my_mod.my_config.subSection.fieldName.desc": "This very important setting is used in this very important way."
}
"""
```

## EnumTranslatable
Enums can implement a special sub-interface of Translatable, [EnumTranslatable](https://fzzyhmstrs.github.io/fconfig/-fzzy%20-config/me.fzzyhmstrs.fzzy_config.util/-enum-translatable/index.html). This interface provides default methods for creating translations of each enum constant.

**NOTE: this translates the enum constants themselves. The field holding the enum gets its own translation following the rules above**

### Prefix
The primary method to override in EnumTranslatable is `prefix()`. Per the documentation, enum translations are in the form `<prefix>.CONSTANT` and `<prefix>.CONSTANT.desc`.
```kotlin
// kotlin

// this enum will have a translation key like "fzzy_config.test_enum.ALPHA" etc.
enum class TestEnum: EnumTranslatable {
    ALPHA,
    BETA,
    GAMMA,
    DELTA,
    EPSILON;

    override fun prefix(): String {
        return "fzzy_config.test_enum"
    }
}
```

```java
//java

// this enum will have a translation key like "my_mod.test_enum.ALPHA" etc.
public enum TestEnum implements EnumTranslatable {
    ANNIE,
    BILBO,
    CODY;

    @NotNull
    @Override
    public String prefix() {
        return "my_mod.test_enum";
    }
}
```