Prieš tęsdami šiandienos paskaitą, pasidarykime Flask svetainę remdamiesi prieš tai buvusiomis temomis. Jei neturite, reikia pasidaryti:
1. Inicijuoti Flask aplikaciją
2. Pridėti FLASK-SQLAlchemy 
3. Sukurkti base.html, index.html template

# Kaip padaryti, kad svetainėje būtų atvaizduojamos info žinutės:

Iš pradžių padarome, kad žinutės būtų atvaizduojamos pagrindiniame html (base.html). Vietoje, kur atvaizduojamas puslapio turinys (page content), prieš pat bloką "block content", įrašome šį kodą:

```<!-- Page Content -->
<div class="container">
    <br>
    {% with messages = get_flashed_messages(with_categories=true) %}
        {% if messages %}
            {% for category, message in messages %}
                <div class="alert alert-{{ category }}">
                    {{ message }}
                </div>
            {% endfor %}
        {% endif %}
    {% endwith %}
    {% block content %}
    {% endblock %}
</div>
```

Šiame kode gaunamos visos žinutės (messages) kartu su kategorijomis (success, danger, error ir pan) ir atvaizduojamas jų tekstas, pagal kategoriją atitinkamai pritaikant bootstrap stilių (atitinkamą spalvą).

Tuomet galime aktyvuoti pranešimo žinutes kode, pavyzdžiui:

```
flash('Sėkmingai prisiregistravote! Galite prisijungti', 'success')
```

Tam kviečiama flash funkcija ir į argumentus paduodamas žinutės tekstas (pirmas argumentas) ir kategorija.

# Kaip sukurti vartotojų registracijos formą

## Inicijuojame login_manager objektą

Panaudosime flask-login, kuris turi daugiau funkcijų, nei tiesiog sessions naudojimas. Flask-login turi login_manager objektą. Jis nuolatos saugos prisijungusį vartotoją ir leis juo operuoti:

```
from flask_login import LoginManager, UserMixin, current_user, logout_user, login_user, login_required

login_manager = LoginManager(app)
login_manager.login_view = 'prisijungti'
```

Viršuje iš flask_login modulio importuojame visus reikiamus objektus ir funkcijas

Toliau: pirma eilutė inicijuoja patį objektą, antra - nurodo html puslapį, kuris bus naudojamas vartotojo įvedimui

## Modifikuojame vartotojo sqlalchemy klasę:

```
class Vartotojas(db.Model, UserMixin):
    __tablename__ = "vartotojas"
    id = db.Column(db.Integer, primary_key=True)
    vardas = db.Column("Vardas", db.String(20), unique=True, nullable=False)
    el_pastas = db.Column("El. pašto adresas", db.String(120), unique=True, nullable=False)
    slaptazodis = db.Column("Slaptažodis", db.String(60), unique=True, nullable=False)
```

Nuo įprastos klasės skiriasi tuo, kad papildomai paveldi importuotą UserMixin klasę.

## Sukuriame įrašo sqlalchemy klasę:

```
class Irasas(db.Model):
    __tablename__ = "irasas"
    id = db.Column(db.Integer, primary_key=True)
    data = db.Column("Data", db.DateTime)
    irasas = db.Column("irasas", db.Integer)
    vartotojas_id = db.Column(db.Integer, db.ForeignKey("vartotojas.id"))
    vartotojas = db.relationship("Vartotojas", backref="irasai")
```

## Sukuriame papildomą metodą:

Kuriuo login_manageris pasiims iš duomenų bazės vartotojo objektą:
```
@login_manager.user_loader
def load_user(vartotojo_id):
    return Vartotojas.query.get(int(vartotojo_id))
```
## Sukuriame formas:

```
from flask_wtf import FlaskForm
from wtforms import SubmitField, BooleanField, StringField, PasswordField
from wtforms.validators import DataRequired, ValidationError, EqualTo
import app


class RegistracijosForma(FlaskForm):
    vardas = StringField('Vardas', [DataRequired()])
    el_pastas = StringField('El. paštas', [DataRequired()])
    slaptazodis = PasswordField('Slaptažodis', [DataRequired()])
    patvirtintas_slaptazodis = PasswordField("Pakartokite slaptažodį", [EqualTo('slaptazodis', "Slaptažodis turi sutapti.")])
    submit = SubmitField('Prisiregistruoti')

    def validate_vardas(self, vardas):
        with app.app.app_context():
            vartotojas = app.Vartotojas.query.filter_by(
                vardas=vardas.data).first()
            if vartotojas:
                raise ValidationError(
                    'Šis el. pašto adresas panaudotas. Pasirinkite kitą.')

    def validate_el_pastas(self, el_pastas):
        with app.app.app_context():
            vartotojas = app.Vartotojas.query.filter_by(
                el_pastas=el_pastas.data).first()
            print(vartotojas)
            if vartotojas:
                raise ValidationError(
                    'Šis vardas panaudotas. Pasirinkite kitą.')


class PrisijungimoForma(FlaskForm):
    el_pastas = StringField('El. paštas', [DataRequired()])
    slaptazodis = PasswordField('Slaptažodis', [DataRequired()])
    prisiminti = BooleanField("Prisiminti mane")
    submit = SubmitField('Prisijungti')

class IrasasForm(FlaskForm):
    irasas = TextAreaField('Irasas', [DataRequired()])
    submit = SubmitField('Prideti irasa')
```

Paaiškinimai:

* Slaptažodis saugomas specialiame PasswordField lauke, kad įvedant jis būtų paslėpiamas.
* patvirtintas_slaptazodis turi validatorių EqualTo, kuris validuoja tik tada, kad šis laukas sutampa su slaptažodžio lauku.
* Po registracijos yra du papildomi metodai, kurie yra meta klaidas, jei įvedami vardai ir el. paštai jau yra duomenų bazėje.
* Prisijungimo formoje yra Boolean tipo laukas prisiminti, kuris vėliau perduos, ar prisijungtą vartotoją reikės prisiminti kompiuteryje.

## Modifikuojame registracijos funkciją

```
@app.route("/registruotis", methods=['GET', 'POST'])
def registruotis():
    db.create_all()
    if current_user.is_authenticated:
        return redirect(url_for('index'))
    form = forms.RegistracijosForma()
    if form.validate_on_submit():
        koduotas_slaptazodis = bcrypt.generate_password_hash(
            form.slaptazodis.data).decode('utf-8')
        vartotojas = Vartotojas(
            vardas=form.vardas.data, el_pastas=form.el_pastas.data, slaptazodis=koduotas_slaptazodis)
        db.session.add(vartotojas)
        db.session.commit()
        flash('Sėkmingai prisiregistravote! Galite prisijungti', 'success')
        return redirect(url_for('index'))
    return render_template('registruotis.html', title='Register', form=form)
```

Paaiškinimai:
Prieš žingsius įsirašome flask_bcrypt (pip install flask_bcrypt)
* Pradžioje importuojamas flask_bcrypt ir sukuriamas bcrypt objektas, kurio dėka vartotojo slaptažodį išsaugosime duomenų bazėje koduotą.
* if current_user.is_authenticated reiškia, kad jei vartotojas jau prisijungęs, vartotojas metamas į kitą puslapį.
* Eilutėje koduotas_slaptazodis sukuriamas užkoduotas slaptažodis, kuris vėliau išsaugomas duomenų bazėje kartu su kitais vartotojo duomenimis.
* flash išmeta žinutę apie pavykusią registraciją

## Registracijos html

```
{% extends "base.html" %}
{% block content %}
    <div class="content-section">
        <form method="POST" action="">
            {{ form.hidden_tag() }}
            <fieldset class="form-group">
                <legend class="border-bottom mb-4">Prisiregistruokite</legend>
                <div class="form-group">
                    {{ form.vardas.label(class="form-control-label") }}

                    {% if form.vardas.errors %}
                        {{ form.vardas(class="form-control form-control-lg is-invalid") }}
                        <div class="invalid-feedback">
                            {% for error in form.vardas.errors %}
                                <span>{{ error }}</span>
                            {% endfor %}
                        </div>
                    {% else %}
                        {{ form.vardas(class="form-control form-control-lg") }}
                    {% endif %}
                </div>
                <div class="form-group">
                    {{ form.el_pastas.label(class="form-control-label") }}
                    {% if form.el_pastas.errors %}
                        {{ form.el_pastas(class="form-control form-control-lg is-invalid") }}
                        <div class="invalid-feedback">
                            {% for error in form.el_pastas.errors %}
                                <span>{{ error }}</span>
                            {% endfor %}
                        </div>
                    {% else %}
                        {{ form.el_pastas(class="form-control form-control-lg") }}
                    {% endif %}
                </div>
                <div class="form-group">
                    {{ form.slaptazodis.label(class="form-control-label") }}
                    {% if form.slaptazodis.errors %}
                        {{ form.slaptazodis(class="form-control form-control-lg is-invalid") }}
                        <div class="invalid-feedback">
                            {% for error in form.slaptazodis.errors %}
                                <span>{{ error }}</span>
                            {% endfor %}
                        </div>
                    {% else %}
                        {{ form.slaptazodis(class="form-control form-control-lg") }}
                    {% endif %}
                </div>
                <div class="form-group">
                    {{ form.patvirtintas_slaptazodis.label(class="form-control-label") }}
                    {% if form.patvirtintas_slaptazodis.errors %}
                        {{ form.patvirtintas_slaptazodis(class="form-control form-control-lg is-invalid") }}
                        <div class="invalid-feedback">
                            {% for error in form.patvirtintas_slaptazodis.errors %}
                                <span>{{ error }}</span>
                            {% endfor %}
                        </div>
                    {% else %}
                        {{ form.patvirtintas_slaptazodis(class="form-control form-control-lg") }}
                    {% endif %}
                </div>
            </fieldset>
            <div class="form-group">
                {{ form.submit(class="btn btn-outline-info") }}
            </div>
        </form>
    </div>
    <div class="border-top pt-3">
        <small class="text-muted">
            Jau turi paskyrą? <a class="ml-2" href="{{ url_for('prisijungti') }}">Prisijunk</a>
        </small>
    </div>
{% endblock content %}
```

Panašu į tai, ką jau darėme anksčiau. Atvaizduojami visi formos laukai ir jų pavadinimai. Taip pat validatorių išmestos žinutės.

## Kuriame prisijungimo funkciją

```
@app.route("/prisijungti", methods=['GET', 'POST'])
def prisijungti():
    if current_user.is_authenticated:
        return redirect(url_for('index'))
    form = forms.PrisijungimoForma()
    if form.validate_on_submit():
        user = Vartotojas.query.filter_by(
            el_pastas=form.el_pastas.data).first()
        if user and bcrypt.check_password_hash(user.slaptazodis, form.slaptazodis.data):
            login_user(user, remember=form.prisiminti.data)
            next_page = request.args.get('next')
            return redirect(next_page) if next_page else redirect(url_for('index'))
        else:
            flash('Prisijungti nepavyko. Patikrinkite el. paštą ir slaptažodį', 'danger')
    return render_template('prisijungti.html', title='Prisijungti', form=form)
```

Paaiškinimai:

* bcrypt.check_password_hash tikrinta, ar formoje įrašytas slaptažodis atitinka duomenų bazėje įrašytą hash kodą.
* Jei taip, kviečia login_user funkciją, kuri aktyvuoja prisijungusį vartotoją (jis tampa current_user, kurį galima visada pasiekti). Funkcijai taip pat paduodamas remember= argumentas iš formos (jei formoje varnelė pažymėta, vartotojas liks prisijungęs ir uždarius interneto naršyklę).
* return redirect(next_page) if next_page else redirect(url_for('index')) nukreipia į puslapį, į kurį einant reikėjo prisijungimo arba į index.

```
{% extends "base.html" %}
{% block content %}
    <div class="content-section">
        <form method="POST" action="">
            {{ form.hidden_tag() }}
            <fieldset class="form-group">
                <legend class="border-bottom mb-4">Prisijunkite</legend>
                <div class="form-group">
                    {{ form.el_pastas.label(class="form-control-label") }}
                    {% if form.el_pastas.errors %}
                        {{ form.el_pastas(class="form-control form-control-lg is-invalid") }}
                        <div class="invalid-feedback">
                            {% for error in form.el_pastas.errors %}
                                <span>{{ error }}</span>
                            {% endfor %}
                        </div>
                    {% else %}
                        {{ form.el_pastas(class="form-control form-control-lg") }}
                    {% endif %}
                </div>
                <div class="form-group">
                    {{ form.slaptazodis.label(class="form-control-label") }}
                    {% if form.slaptazodis.errors %}
                        {{ form.slaptazodis(class="form-control form-control-lg is-invalid") }}
                        <div class="invalid-feedback">
                            {% for error in form.slaptazodis.errors %}
                                <span>{{ error }}</span>
                            {% endfor %}
                        </div>
                    {% else %}
                        {{ form.slaptazodis(class="form-control form-control-lg") }}
                    {% endif %}
                </div>
                <div class="form-check">
                    {{ form.prisiminti(class="form-check-input") }}
                    {{ form.prisiminti.label(class="form-check-label") }}
                </div>
            </fieldset>
            <div class="form-group">
                {{ form.submit(class="btn btn-outline-info") }}
            </div>
        </form>
    </div>
    <div class="border-top pt-3">
        <small class="text-muted">
<!--            Already Have An Account? <a class="ml-2" href="{{ url_for('index') }}">Sign In</a>-->
        </small>
    </div>
{% endblock content %}
```

## Atsijungimo funkcija
```
@app.route("/atsijungti")
def atsijungti():
    logout_user()
    return redirect(url_for('index'))
```

Viskas paprasta: logout_user() tiesiog atjungia prisijungusį vartotoją (current_user nuo šio yra None)

## Sutvarkome pagrindinį meniu:

```
<!-- Navigation -->
<nav class="navbar navbar-expand-lg navbar-dark bg-primary static-top">
    <div class="container">
        <a class="navbar-brand" href="/">Vartotojai</a>
        <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarResponsive"
                aria-controls="navbarResponsive" aria-expanded="false" aria-label="Toggle navigation">
            <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="navbarResponsive">
            <ul class="navbar-nav ml-auto">
                <li class="nav-item">
                    <a class="nav-link" href="/">Home</a>
                </li>
                <li class="nav-item">
                    <a class="nav-link" >|</a>
                </li>
                {% if current_user.is_authenticated %}
                <li class="nav-item">
                    <a class="nav-link" href="/irasai">Įrašai</a>
                </li>
                <li class="nav-item">
                    <a class ="nav-link" href="/naujas_irasas">Naujas irasas</a>
                </li>
                <li class="nav-item">
                    <a class="nav-link" href="/paskyra">Paskyra</a>
                </li>
                <li class="nav-item">
                    <a class="nav-link" href="/atsijungti">Atsijungti</a>
                </li>
                {% else %}
                <li class="nav-item">
                    <a class="nav-link" href="/registruotis">Registruotis</a>
                </li>
                <li class="nav-item">
                    <a class="nav-link" href="/prisijungti">Prisijungti</a>
                </li>
                {% endif %}
            </ul>
        </div>
    </div>
</nav>
```

Padarome, kad meniu Įrašai ir Atsijungti būtų matomi tik vartotojui prisijungus, o Registruotis ir Prisijungti – tik atsijungus.

## Sukuriame vartotojo įrašų atvaizdavimo funkciją
```
@app.route("/irasai")
@login_required
def records():
    visi_irasai = Irasas.query.filter_by(vartotojas_id=current_user.id).order_by(
        Irasas.data.desc()).all()
    return render_template("irasai.html", visi_irasai=visi_irasai, datetime=datetime.datetime)
```
Ji tiesiog nukelia į irasai.html puslapį. Atkreipkite dėmesį, kad ant funkcijos uždėtas dekoratorius @login_required, todėl puslapis bus atvaizduojamas tik prisijungus vartotojui. Įrašus surušiuojame pagal įrašo sukūrimo laiką. 

## Įrašų puslapio html:
```
{% extends "base.html" %}

{% block content %}

<h1>Čia yra vartotojo {{ current_user.vardas}} įrašai</h1>

{% if visi_irasai %}
{% for irasas in visi_irasai %}
<hr>
<p>Irasas: {{irasas.irasas}}</p>
<p> bla </p>
<p>Postinimo data: {{ datetime.strftime(irasas.data, "%Y-%m-%d %H:%M:%S")}}</p>
{% else %}
{% endfor %}
{% endif %}

{% endblock %}
```

Atvaizduojame puslapį, kuris gali būti rodomas tik vartotojui prisijungus. Jame, per current_user, galime pasiekti būtent prisijungusio vartotojo duomenis. Iteruojame visus įrašus.

## Sukuriame vartotojo įrašų pridėjimo funkciją
```
@app.route("/naujas_irasas", methods=["GET", "POST"])
def new_record():
    db.create_all()
    forma = forms.IrasasForm()
    if forma.validate_on_submit():
        naujas_irasas = Irasas(irasas=form.irasas.data, vartotojas_id=current_user.id, data=datetime.datetime.now())
        db.session.add(naujas_irasas)
        db.session.commit()
        flash(f"Įrašas sukurtas", 'success')
        return redirect(url_for('records'))
    return render_template("prideti_irasa.html", form=forma)
```

Įrašo pridėjimo HTML:

```
{% extends "base.html" %}

{% block content %}

<form method="post" action="#">
    {{ form.hidden_tag() }}
    <div class="form-group">
        {{ form.irasas.label(class="form-control-label") }}
        {{ form.irasas(class="form-control") }}
    </div>
    <br>
    {{ form.submit }}
</form>
{% endblock %}
```
**Paskaitos kodas**: https://github.com/MantasSka/CA_Python/tree/master/67-Flask-Naudotojai

## Užduotis:

**Nesudėtinga**: Atkartoti šiandienos medžiagą, pamėginti suprogramuoti aplikaciją patiems

**Sudėtinga**: Padaryti biudžeto programą kurioje galime surašyti savo išlaidas ir pajamas remiantis šiandienos tema. 








