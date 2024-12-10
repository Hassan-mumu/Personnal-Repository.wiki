# TP7 ‐ Spécifications et implémentation
## Pydoc Fraction
Help on module Fraction:                                                                                                                                                           

NAME
    Fraction

CLASSES
    builtins.Exception(builtins.BaseException)
        DenominatorIsZero
        NotAFractionError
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
     |         - other doit etre de type Fraction
     |         - other doit avoir un dénominateur != 0
     |         - other doit avoir un numerator qui est un entier
     |      POST :
     |         - renvoie la somme de la fraction de type Fraction
     |         - sinon soulève une erreur
     |
     |  __eq__(self, other)
     |      Overloading of the == operator for fractions
     |
     |      PRE :
     |          - other doit etre de type Fraction
     |          - other doit avoir un dénominateur != 0
     |          - other doit avoir un numerator qui est un entier                                                                                                                  
     |      POST :
     |          - Renvoie un booleen True si les numérateur et le denominateur des
     |              fractions sous leur formes réduites sont égaux et False sinon
     |          - Soulève une erreur si other ne respecte pas les précondition
     |
     |  __float__(self)
     |      Returns the decimal value of the fraction
     |
     |      PRE :  -
     |      POST : renvoie la division du numerator sur le dénominateur sous forme d'un float
     |
     |  __init__(self, num=0, den=1)
     |      This builds a fraction based on some numerator and denominator.
     |                                                                                                                                                                             
     |      PRE :
     |          - num prend un entier et den prend un entier != de 0
     |      POST :
     |          - créer une fraction "numerateur"/"denominateur" sous sa forme réduite
     |          - soulève une erreur si le denminateur est 0
     |          - soulève une erreur si le type des parametres est diffèrent d'un entier
     |
     |  __mul__(self, other)
     |      Overloading of the * operator for fractions
     |
     |      PRE :
     |         - other doit etre de type Fraction
     |         - other doit avoir un dénominateur != 0
     |         - other doit avoir un numerator qui est un entier                                                                                                                   
     |      POST :
     |         - renvoie la multiplication de la fraction de type Fraction
     |         - sinon soulève une erreur
     |
     |  __pow__(self, other)
     |      Overloading of the ** operator for fractions
     |
     |      PRE :
     |          - other doit etre de type int ou float
     |      POST :
     |          - renvoie la fraction à la puissance other
     |          - sinon soulève une erreur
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
     |          - other doit etre de type Fraction
     |          - other doit avoir un dénominateur != 0
     |          - other doit avoir un numerator qui est un entier
     |       POST :                                                                                                                                                                
     |          - renvoie la différence de la fraction de type Fraction
     |          - sinon soulève une erreur
     |
     |  __truediv__(self, other)
     |      Overloading of the / operator for fractions
     |
     |      PRE :
     |          - other doit etre de type Fraction
     |          - other doit avoir un dénominateur != 0
     |          - other doit avoir un numerator qui est un entier
     |       POST :
     |          - renvoie la division entière de la fraction de type Fraction
     |          - sinon soulève une erreur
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
     |          - other doit etre de type Fraction                                                                                                                                 
     |          - other doit avoir un dénominateur != 0
     |          - other doit avoir un numerator qui est un entier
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
     |  reduced_form(self, fraction)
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

    class NotAFractionError(builtins.Exception)
     |  Method resolution order:                                                                                                                                                   
     |      NotAFractionError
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
                                                                                                                                                                                   
FUNCTIONS
    demo_fraction()
## Classe Fraction :
lien vers la classe Fraction : https://github.com/Hassan-mumu/Personnal-Repository/blob/master/Fraction.py

## Dema Classe Fraction :
liens vers la démo de la classe Fraction : https://github.com/Hassan-mumu/Personnal-Repository/blob/master/main.py

## Vidéo explicative :
ps -  (si vous métez en x1,25 ça fait moins de 2minutes) :

https://github.com/user-attachments/assets/8133eec3-519e-43a1-bc7d-112169133773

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


