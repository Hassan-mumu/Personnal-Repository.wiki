# TP7 ‐ Spécifications et implémentation

## Classe Fraction :
lien vers la classe Fraction : https://github.com/Hassan-mumu/Personnal-Repository/blob/master/Fraction.py

## Dema Classe Fraction :
liens vers la démo de la classe Fraction : https://github.com/Hassan-mumu/Personnal-Repository/blob/master/main.py

## Vidéo explicative :
ps -  (si vous métez en x1,25 ça fait moins de 2minutes) :

https://github.com/user-attachments/assets/8133eec3-519e-43a1-bc7d-112169133773

***

# TP9 - Validation
## Excel :
liens vers le tableau excel du test de la classe Fraction : 

[rapport_test_unitaire.xlsx](https://github.com/user-attachments/files/18086319/rapport_test_unitaire.xlsx)

## Test unitaire
liens vers le test unitaire de la classe Fraction :
 https://github.com/Hassan-mumu/Personnal-Repository/blob/master/test_fraction.py

## Code coverage 

Ici le code coverage du programme est à 100% quand j'effectue le run du test unitaire, montrant bel et bien que le total de chaque test effectuer couvre la totalité du code, en passant par toutes les lignes du programmes, cela ne garantit pas que le code est sans faille à 100% mais aumoin chaque situation par lequel le programme pourrait rentré est testé.

## Vidéo Explicative
https://github.com/user-attachments/assets/ea547da6-1832-404c-95c0-f43b12edcebf

## rapport sur l’utilisation du linter pour ma classe `Fraction`:

liens vers le linter:
https://github.com/Hassan-mumu/Personnal-Repository/blob/master/.pylintrc

Voici une analyse détaillée de ma configuration de linter appliquée à ma classe `Fraction`. Chaque choix que j’ai fait est justifié en fonction des besoins spécifiques de mon projet et de mes préférences de développement.

---

#### **Section : [MESSAGES CONTROL]**

1. **`C0114` (Missing module docstring)**  
   - J’ai désactivé ce message parce que ma classe est suffisamment documentée avec des docstrings au niveau des classes et des méthodes. Ajouter une docstring au module n’apporterait pas de valeur supplémentaire dans ce cas précis.

2. **`C0116` (Missing function or method docstring)**  
   - Certaines méthodes, comme des propriétés ou des utilitaires simples, n’ont pas besoin de docstrings détaillées. J’ai préféré désactiver ce message pour éviter un surplus de documentation inutile.

3. **`C0301` (Line too long)**  
   - J’ai fixé une limite de longueur de ligne à 120 caractères, ce qui me permet d’écrire des expressions complexes ou des chaînes de documentation sans devoir constamment couper les lignes. Cela rend mon code plus lisible et plus fluide.

4. **`W0107` (Unnecessary pass)**  
   - Pendant le développement, il arrive que j’utilise `pass` temporairement dans certaines méthodes ou blocs. Désactiver ce message m’aide à me concentrer sur l’essentiel sans être distrait par des remarques inutiles.

5. **`R0201` (Method could be a function)**  
   - J’utilise des méthodes statiques (`@staticmethod`) pour certaines fonctions utilitaires comme `pgcd` ou `is_correct`. Bien que ces méthodes puissent techniquement être des fonctions indépendantes, les regrouper dans ma classe améliore l’organisation et la lisibilité.

6. **`C0103` (Invalid variable name)**  
   - Dans des contextes spécifiques, comme des boucles ou des calculs mathématiques, j’utilise souvent des noms de variables courts comme `i`, `j`, ou `_`. Désactiver ce message me permet de travailler plus efficacement sans sacrifier la clarté.

---

#### **Section : [FORMAT]**

1. **`max-line-length=120`**  
   - J’ai choisi cette limite pour éviter de couper les lignes trop souvent, notamment dans des docstrings ou des calculs complexes. Cela rend mon code plus lisible tout en restant raisonnablement compact.

---

#### **Section : [DESIGN]**

1. **`max-branches=12`**  
   - Certaines méthodes de ma classe, comme les surcharges d’opérateurs ou les vérifications de type, nécessitent plusieurs branches conditionnelles. J’ai fixé cette limite pour permettre une implémentation complète sans être pénalisé pour la complexité inhérente à ces fonctionnalités.

2. **`max-statements=50`**  
   - Ma classe `Fraction` propose de nombreuses fonctionnalités, et cette limite me permet de tout inclure sans devoir fragmenter la classe de manière artificielle. Cela garantit une structure cohérente et centralisée.

3. **`max-attributes=7`**  
   - Bien que ma classe utilise peu d’attributs (`__numerator`, `__denominator`), cette limite me permet de garder une marge pour des extensions futures tout en maintenant une bonne conception.

---

#### **Section : [BASIC]**

1. **`good-names=i,j,k,_,x,y,z`**  
   - Ces noms courts sont fréquents dans des calculs mathématiques ou des boucles simples. En les autorisant, je m’assure que mon code reste concis et facile à lire dans ces contextes.

---

#### **Section : [TYPECHECK]**

1. **`ignore-mixin-members=yes`**  
   - Cette option m’évite de recevoir des faux positifs pour des membres hérités ou générés dynamiquement. C’est particulièrement utile dans des environnements où le typage statique peut être partiellement contourné.

---

### Modification effectuer

Première analyse de mon fichier sur base du linter: 
---
![47](https://github.com/user-attachments/assets/9512944f-a432-4ef7-80f6-fb3ced4dde44)

Ajout d'une docstring pour la classe "DenominatorIsZero" et "ZeroDivisionError" :
---
![68](https://github.com/user-attachments/assets/4f9e1388-3cf2-4694-8a41-90768f95936d)

Retrait des parenthèses en trop dans la méthode is_correct :
---
![89](https://github.com/user-attachments/assets/01b3b5a9-8ecb-44fd-949e-33f34153e160)

Suppression de la ligne TODO :
---
![100](https://github.com/user-attachments/assets/286c8ac6-8e20-4864-a6ff-338b44b4cebe)


Je suis satisfait de ma configuration, car elle est adaptée à mon style de travail et me permet de me concentrer sur l’essentiel tout en respectant les bonnes pratiques.

## Pydoc Fraction

`
Help on module Fraction:

NAME
    Fraction

CLASSES
    builtins.Exception(builtins.BaseException)
        DenominatorIsZero
        WrongTypeError
    builtins.object
        Fraction

    class DenominatorIsZero(builtins.Exception)
     |  Method resolution order:
     |      DenominatorIsZero
     |      builtins.Exception
     |      builtins.BaseException
     |      builtins.object
     |
     |  Data descriptors defined here:
     |
     |  __weakref__
     |      list of weak references to the object (if defined)
     |                                                                                                                                                                             
     |  ----------------------------------------------------------------------
     |  Methods inherited from builtins.Exception:
     |  
     |  __init__(self, /, *args, **kwargs)
     |      Initialize self.  See help(type(self)) for accurate signature.
     |  
     |  ----------------------------------------------------------------------
     |  Static methods inherited from builtins.Exception:
     |
     |  __new__(*args, **kwargs) from builtins.type
     |      Create and return a new object.  See help(type) for accurate signature.
     |
     |  ----------------------------------------------------------------------
     |  Methods inherited from builtins.BaseException:
     |
     |  __delattr__(self, name, /)
     |      Implement delattr(self, name).
     |
     |  __getattribute__(self, name, /)
     |      Return getattr(self, name).
     |
     |  __reduce__(...)
     |      Helper for pickle.
     |
     |  __repr__(self, /)
     |      Return repr(self).
     |
     |  __setattr__(self, name, value, /)
     |      Implement setattr(self, name, value).                                                                                                                                  
     |
     |  __setstate__(...)
     |
     |  __str__(self, /)
     |      Return str(self).
     |
     |  add_note(...)
     |      Exception.add_note(note) --
     |      add a note to the exception
     |
     |  with_traceback(...)
     |      Exception.with_traceback(tb) --
     |      set self.__traceback__ to tb and return self.
     |
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from builtins.BaseException:
     |
     |  __cause__
     |      exception cause
     |
     |  __context__
     |      exception context
     |
     |  __dict__
     |
     |  __suppress_context__
     |
     |  __traceback__
     |                                                                                                                                                                             
     |  args

    class Fraction(builtins.object)
     |  Fraction(num=0, den=1)
     |
     |  Class representing a fraction and operations on it
     |
     |  Author : D. Alhssanesanee
     |  Date : October 2024
     |  This class allows fraction manipulations through several operations.
     |
     |  Methods defined here:
     |
     |  __add__(self, other)
     |      Overloading of the + operator for fractions
     |
     |      PRE :
     |         - other peut etre de type Fraction, int ou float. Si other est de type int ou float, elle sera convertit en Fraction
     |      POST :
     |         - renvoie la somme de la fraction de type Fraction
     |      RAISE:
     |         - WrongTypeError si other est differents de int, float ou une Fraction
     |
     |  __eq__(self, other)
     |      Overloading of the == operator for fractions
     |      PRE :
     |          - other peut etre de type Fraction, int ou float. Si other est de type int ou float, elle sera convertit en Fraction
     |      POST :
     |          - Renvoie un booleen True si les numérateur et le denominateur des                                                                                                 
     |              fractions sous leur formes réduites sont égaux et False sinon
     |      RAISES :
     |          - WrongTypeError si other est differents de int, float ou une Fraction
     |
     |  __float__(self)
     |      Returns the decimal value of the fraction
     |
     |      PRE : -
     |      POST : renvoie la division du numerator sur le dénominateur sous forme d'un float
     |
     |  __init__(self, num=0, den=1)
     |      This builds a fraction based on some numerator and denominator.
     |
     |      PRE :
     |          - num prend un entier et den prend un entier != de 0
     |      POST :
     |          - créer une fraction "numerateur"/"denominateur" sous sa forme réduite
     |      RAISE :
     |          - TypError si le type des parametres est diffèrent d'un entier
     |          - DenominatorIsZero si le denominateur est 0
     |
     |  __mul__(self, other)
     |      Overloading of the * operator for fractions
     |
     |      PRE :
     |         - other doit etre de type Fraction, int ou float
     |      POST :
     |         - renvoie la multiplication de la fraction de type Fraction
     |      RAISE:                                                                                                                                                                 
     |         - WrongTypeError si other est differents de int, float ou une Fraction
     |
     |  __pow__(self, other)
     |      Overloading of the ** operator for fractions
     |
     |      PRE :
     |          - other doit etre de type int ou float
     |      POST :
     |          - renvoie la fraction à la puissance other
     |      RAISES :
     |          - TypeError si other est différent de int ou float
     |
     |  __str__(self)
     |      Return a textual representation of the reduced form of the fraction
     |
     |      PRE : -
     |      POST :
     |          - renvoie la chaine "numerator/denominator"
     |
     |  __sub__(self, other)
     |      Overloading of the - operator for fractions
     |
     |      PRE :
     |         - other doit etre de type Fraction, int ou float
     |      POST :
     |         - renvoie la différence de la fraction de type Fraction
     |      RAISE:
     |         - WrongTypeError si other est differents de int, float ou une Fraction
     |                                                                                                                                                                             
     |  __truediv__(self, other)
     |      Overloading of the / operator for fractions
     |      PRE :
     |          - other peut etre de type Fraction, int ou float. Si other est de type int ou float, elle sera convertit en fraction
     |       POST :
     |          - renvoie la division entière de la fraction de type Fraction
     |      RAISE:
     |          - WrongTypeError si other est different de int, float ou une Fraction
     |
     |  as_mixed_number(self)
     |      Return a textual representation of the reduced form of the fraction as a mixed number
     |
     |      A mixed number is the sum of an integer and a proper fraction
     |
     |      PRE : -
     |      POST :
     |          - renvoie la chaine "numerator + 1/denominator"
     |
     |  is_adjacent_to(self, other)
     |      Check if two fractions differ by a unit fraction.
     |
     |      PRE :
     |          - other peut-etre de type Fraction, int ou float (qui sera convertit en fraction)
     |      POST :
     |          - Renvoie True si |self - other| = 1/(n) pour un entier n > 0
     |
     |  is_integer(self)
     |      Check if a fraction is integer (ex : 8/4, 3, 2/2, ...)
     |                                                                                                                                                                             
     |      PRE : -
     |      POST : renvoie un boleen True si le denominateur vaut 1 et False sinon
     |
     |  is_proper(self)
     |      Check if the absolute value of the fraction is < 1
     |
     |      PRE : -
     |      POST : renvoie un booleen True si la fraction est propre et False sinon
     |
     |  is_unit(self)
     |      Check if a fraction's numerator is 1 in its reduced form
     |
     |      PRE :   -
     |      POST :  renvoie True si le numérateur vaut 1 sous sa forme réduite et False sinon
     |
     |  is_zero(self)
     |      Check if a fraction's value is 0
     |
     |      PRE : -
     |      POST : renvoie un booleen True si le numérateur vaut 0 et False sinon
     |
     |  ----------------------------------------------------------------------
     |  Static methods defined here:
     |
     |  convert_to_fraction(other)
     |      Converti un integer ou un float en une Fraction.
     |
     |      PRE :
     |      - other est un int ou un float                                                                                                                                         
     |      POST :
     |      - renvoie une instance Fraction équivalente à other
     |      - si other ne peut pas etre convertit en Fraction, soulève une erreur
     |
     |  is_correct(other)
     |
     |  pgcd(a, b)
     |
     |  ----------------------------------------------------------------------
     |  Readonly properties defined here:
     |
     |  denominator
     |
     |  numerator
     |
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |
     |  __dict__
     |      dictionary for instance variables (if defined)
     |
     |  __weakref__
     |      list of weak references to the object (if defined)
     |
     |  ----------------------------------------------------------------------
     |  Data and other attributes defined here:
     |
     |  __hash__ = None
                                                                                                                                                                                   
    class WrongTypeError(builtins.Exception)
     |  Method resolution order:
     |      WrongTypeError
     |      builtins.Exception
     |      builtins.BaseException
     |      builtins.object
     |
     |  Data descriptors defined here:
     |
     |  __weakref__
     |      list of weak references to the object (if defined)
     |
     |  ----------------------------------------------------------------------
     |  Methods inherited from builtins.Exception:
     |
     |  __init__(self, /, *args, **kwargs)
     |      Initialize self.  See help(type(self)) for accurate signature.
     |
     |  ----------------------------------------------------------------------
     |  Static methods inherited from builtins.Exception:
     |
     |  __new__(*args, **kwargs) from builtins.type
     |      Create and return a new object.  See help(type) for accurate signature.
     |
     |  ----------------------------------------------------------------------
     |  Methods inherited from builtins.BaseException:
     |
     |  __delattr__(self, name, /)
     |      Implement delattr(self, name).                                                                                                                                         
     |
     |  __getattribute__(self, name, /)
     |      Return getattr(self, name).
     |
     |  __reduce__(...)
     |      Helper for pickle.
     |
     |  __repr__(self, /)
     |      Return repr(self).
     |
     |  __setattr__(self, name, value, /)
     |      Implement setattr(self, name, value).
     |
     |  __setstate__(...)
     |
     |  __str__(self, /)
     |      Return str(self).
     |
     |  add_note(...)
     |      Exception.add_note(note) --
     |      add a note to the exception
     |
     |  with_traceback(...)
     |      Exception.with_traceback(tb) --
     |      set self.__traceback__ to tb and return self.
     |
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from builtins.BaseException:
     |                                                                                                                                                                             
     |  __cause__
     |      exception cause
     |
     |  __context__
     |      exception context
     |
     |  __dict__
     |
     |  __suppress_context__
     |
     |  __traceback__
     |
     |  args

FILE
`

***
