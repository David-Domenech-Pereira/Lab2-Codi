# Lab 2 – Frontend Basics (Twig, Less, jQuery)

Com a tal fer els exercicis no compta per a nota, però si els pengeu al Moodle podré tenir-ho en compte.

Vull que no els feu amb IA per a que entengueu el que esteu fent, si teniu algun dubte o alguna cosa que no sabeu fer, feu un mail a david.domenech@urv.cat

Per a fer aquests exercicis, s'ha d'haver fet els "Exercicis Lab 1", en concret la part de Symfony.

---

## Introducció a Twig

Per a començar farem un exercici molt simple per a donar-vos la benvinguda al funcionament de Twig.

Recuperem el que teníem de la sessió anterior: una taula a BD per cotxes.

### Variables

Al controlador passem variables a la vista:

```php
#[Route('/hello/demo', name: 'app_hello_demo')]
public function helloDemo(): Response
{
    $firstCar = $this->carRepository->find(1);

    return $this->render(
        'demo/hello_demo.html.twig',
        [
            'text' => $firstCar->getName(),
        ]
    );
}
```

En Twig sempre que vulguem imprimir el valor d'una variable farem servir `{{ variable }}`.

Si tenim un objecte podem accedir directament als seus getters:

```twig
{{ car.name }}  {# Equivalent a $car->getName() #}
```

### Condicionals

Els condicionals s'afegeixen amb `{% if (...) %}` i han d'acabar sempre amb `{% endif %}`:

```twig
{% if (alumnes >= 10) %}
    <p>Hi ha molts alumnes</p>
{% endif %}
```

Per exemple, mostrar un text si el cotxe és un Toyota:

```twig
<h1>El nom del cotxe es {{ text }}</h1>

{% if text == "Toyota" %}
    <p>El cotxe és un Toyota</p>
{% else %}
    <p>El cotxe no és un Toyota</p>
{% endif %}
```

### Bucles

Primer agafem tots els cotxes al Controller:

```php
#[Route('/hello/demo', name: 'app_hello_demo')]
public function helloDemo(): Response
{
    $allCars = $this->carRepository->findAll();

    return $this->render(
        'demo/hello_demo.html.twig',
        [
            'cars' => $allCars,
        ]
    );
}
```

A la vista fem un bucle:

```twig
<h1>Llistat de cotxes</h1>

{% for car in cars %}
    <p>{{ car.name }}</p>
{% endfor %}
```

---

## Jerarquia de vistes

Twig ens permet herència de vistes per evitar repetir codi (header, footer...).

La vista `base.html.twig` és el pare de totes les pàgines:

```twig
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>{% block title %}Welcome!{% endblock %}</title>
    {% block stylesheets %}{% endblock %}
    {% block javascripts %}{% endblock %}
</head>
<body>
    {% block body %}{% endblock %}
</body>
</html>
```

Des del fitxer fill extenem i omplim els blocs:

```twig
{% extends 'base.html.twig' %}

{% block body %}
    <h1>Llistat de cotxes</h1>

    {% for car in cars %}
        <p>{{ car.name }}</p>
    {% endfor %}
{% endblock %}
```

---

## Estils

### Inline (no recomanat)

```twig
<p style="color: red">{{ car.name }}</p>
```

### Classes CSS

```twig
{% block stylesheets %}
<style>
.car-name {
    color: red;
}
</style>
{% endblock %}

{% block body %}
{% for car in cars %}
    <p class="car-name">{{ car.name }}</p>
{% endfor %}
{% endblock %}
```

### Less (recomanat)

Creeu el fitxer `public/styles/car.less` amb les classes CSS.

Afegiu al `base.html.twig`:

```html
<link rel="stylesheet/less" type="text/css" href="/styles/car.less" />
<script src="https://cdn.jsdelivr.net/npm/less"></script>
```

---

## Javascript amb jQuery

Creeu `public/js/cars.js`:

```javascript
$(document).ready(function () {
    $(".important").hover(
        function () {
            $(this).css("text-decoration", "underline");
        },
        function () {
            $(this).css("text-decoration", "none");
        }
    );
});
```

Afegiu jQuery i el vostre fitxer al `base.html.twig`:

```html
<script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>
<script src="/js/cars.js"></script>
```

Per carregar el JS només en una pàgina concreta, poseu-lo al bloc `javascripts` del fill:

```twig
{% block javascripts %}
    <script src="/js/cars.js"></script>
{% endblock %}
```

---

## Exercicis

1. Afegiu el `id` del cotxe a la taula del bucle que heu fet.

2. Poseu els elements dins d'una llista `<ul><li>` en lloc d'un `<p>`.

3. Creeu una classe CSS `car-special` que posi el text en negreta. Afegiu-la **només** als cotxes que siguin un Toyota, usant un condicional Twig.

4. Canvieu el codi JS per fer servir la **classe** `important` en lloc del `id` (recordeu que no hi pot haver 2 elements amb el mateix id).

5. Feu que el codi JS sigui específic de la pàgina de cotxes: poseu-lo dins del bloc `{% block javascripts %}` del fill, no al `base.html.twig`.
