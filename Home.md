# Welcome to the Magento-MEP wiki!

## Some twig examples

**Filter empty or wrong image url's, just put out the image when it has a png,jpg or jpeg at the end and if not we put a placeholder image**

```
{% if ( 'jpg' in image ) or ( 'jpeg' in image ) or ( 'png' in image )  %}
  {{ image }}
{% else %}
  {% set image = 'http://www.domain.de/media/.../image.jpg' %}
{% endif %}
```

**Export category path into individual columns**

```
{{ _category }} {% set category_names = _category|split('/') %}
  {{ category_names[0] }} {{ category_names[1] }} 
  {{ category_names[2] }} {{ category_names[3] }} ...
```

**Check whether there is a parent product or not**

If the ID of the parent product and the ID of the Simples are not the same then there is no parent product. This is only to simple products which are not visible (visibility 1) tested.

```
{% if (entity_id != entity_id_1) and (visibility == '1') or (visibility == '2') 
or (visibility == '4') %}
        {{ Additional output }}
{% endif %}
```

**Export different images from different type like base, simple or thumbnail (you also need to add the image attribute three times)**

```bild1;bild2;bild3;
{{ image_url }};{{ image_url_1 }};{{ image_url_2 }};
```

**Example URL with s-parameter for BCP Modul and some tracking**

```
"{{ url }}.html?{% if entity_id != '' %}s={{ entity_id }}&{% endif }
utm_source=affilinet&utm_medium=produktdaten";
```

**Remove the last character from the url**

```{{ url|slice(0,-1) }}```

**Replace some character with nothing**

```{{ url|replace({'"':''}) }}```

**Use custom options example**
```{% set optionsName = '' %}
{% if _options is not empty %}
    {% for option in _options if option.values is not empty %}
        {% for value in option.values if value.price <= 0 and value.sku is empty %}
            {% set optionsName = ' ' ~ optionsName ~ ' ' ~ value.title  %}
        {% endfor %}
    {% endfor %}
{% endif %} ```