<p align="center">
<a href="https://stillrunning.school/"><img src="img/hero.svg" width="100%" alt="StillRunning.school. Los lenguajes que siguen en producción. The languages still running in production."></a>
</p>

<p align="center">
<a href="https://stillrunning.school/es/"><img src="img/start-es.svg" height="46" alt="Empezar en español"></a>
&nbsp;
<a href="https://stillrunning.school/en/"><img src="img/start-en.svg" height="46" alt="Start in English"></a>
</p>

<p align="center">
Cada cierto tiempo alguien anuncia la muerte de estos lenguajes. Mientras tanto, siguen pagando tu nómina.<br>
<em>Every so often someone announces the death of these languages. Meanwhile, they keep paying your salary.</em>
</p>

<h3 align="center">Clásicos en producción · <em>Classics in production</em></h3>

<p align="center">
<a href="https://stillrunning.school/en/courses/cobol/"><img src="img/cobol.svg" width="88" alt="COBOL, 1959"></a>
<a href="https://stillrunning.school/en/courses/ocaml/"><img src="img/ocaml.svg" width="88" alt="OCaml, 1996"></a>
<a href="https://stillrunning.school/en/courses/ibm-i-rpg/"><img src="img/ibm-i-rpg.svg" width="88" alt="IBM i / RPG, 1988"></a>
<a href="https://stillrunning.school/en/courses/fortran/"><img src="img/fortran.svg" width="88" alt="Fortran, 1957"></a>
<a href="https://stillrunning.school/en/courses/erlang/"><img src="img/erlang.svg" width="88" alt="Erlang, 1986"></a>
<a href="https://stillrunning.school/en/courses/haskell/"><img src="img/haskell.svg" width="88" alt="Haskell, 1990"></a>
<a href="https://stillrunning.school/en/courses/prolog/"><img src="img/prolog.svg" width="88" alt="Prolog, 1972"></a>
<a href="https://stillrunning.school/en/courses/pascal/"><img src="img/pascal.svg" width="88" alt="Pascal, 1970"></a>
<a href="https://stillrunning.school/en/courses/common-lisp/"><img src="img/common-lisp.svg" width="88" alt="Common Lisp, 1984"></a>
<a href="https://stillrunning.school/en/courses/x86-asm/"><img src="img/x86-asm.svg" width="88" alt="x86 Assembly, 1978"></a>
<a href="https://stillrunning.school/en/courses/jcl-zos/"><img src="img/jcl-zos.svg" width="88" alt="JCL / z/OS, 1964"></a>
<a href="https://stillrunning.school/en/courses/ada/"><img src="img/ada.svg" width="88" alt="Ada, 1983"></a>
<a href="https://stillrunning.school/en/courses/perl/"><img src="img/perl.svg" width="88" alt="Perl, 1987"></a>
</p>

<h3 align="center">Lenguajes de hoy · <em>Languages of today</em></h3>

<p align="center">
<a href="https://stillrunning.school/en/courses/python/"><img src="img/python.svg" width="88" alt="Python, 1991"></a>
<a href="https://stillrunning.school/en/courses/sql/"><img src="img/sql.svg" width="88" alt="SQL, 1974"></a>
<a href="https://stillrunning.school/en/courses/java/"><img src="img/java.svg" width="88" alt="Java, 1995"></a>
<a href="https://stillrunning.school/en/courses/javascript/"><img src="img/javascript.svg" width="88" alt="JavaScript, 1995"></a>
<a href="https://stillrunning.school/en/courses/typescript/"><img src="img/typescript.svg" width="88" alt="TypeScript, 2012"></a>
<a href="https://stillrunning.school/en/courses/go/"><img src="img/go.svg" width="88" alt="Go, 2009"></a>
<a href="https://stillrunning.school/en/courses/rust/"><img src="img/rust.svg" width="88" alt="Rust, 2010"></a>
<a href="https://stillrunning.school/en/courses/c/"><img src="img/c.svg" width="88" alt="C, 1972"></a>
<a href="https://stillrunning.school/en/courses/cpp/"><img src="img/cpp.svg" width="88" alt="C++, 1985"></a>
<a href="https://stillrunning.school/en/courses/csharp/"><img src="img/csharp.svg" width="88" alt="C#, 2000"></a>
<a href="https://stillrunning.school/en/courses/php/"><img src="img/php.svg" width="88" alt="PHP, 1995"></a>
<a href="https://stillrunning.school/en/courses/ruby/"><img src="img/ruby.svg" width="88" alt="Ruby, 1995"></a>
<a href="https://stillrunning.school/en/courses/bash/"><img src="img/bash.svg" width="88" alt="Bash, 1989"></a>
<a href="https://stillrunning.school/en/courses/elixir/"><img src="img/elixir.svg" width="88" alt="Elixir, 2012"></a>
<a href="https://stillrunning.school/en/courses/git/"><img src="img/git.svg" width="88" alt="Git, 2005"></a>
<a href="https://stillrunning.school/en/courses/lua/"><img src="img/lua.svg" width="88" alt="Lua, 1993"></a>
<a href="https://stillrunning.school/en/courses/r/"><img src="img/r.svg" width="88" alt="R, 1993"></a>
<a href="https://stillrunning.school/en/courses/octave/"><img src="img/octave.svg" width="88" alt="MATLAB and Octave, 1984"></a>
</p>

<p align="center">
<sub>Cada casilla es un lenguaje con su año de nacimiento. Entra en una para ver sus cursos.<br><em>Each square is a language with its year of birth. Open one to see its courses.</em></sub>
</p>

<h3 align="center">Aquí no se simula nada · <em>Nothing here is simulated</em></h3>

El primer ejercicio del curso de Fortran. Tu código sale del navegador, pasa por un compilador de verdad y vuelve con lo que haya pasado.<br>
<em>The first exercise of the Fortran course. Your code leaves the browser, goes through a real compiler and comes back with whatever happened.</em>

```fortran
program first_program
  implicit none
  integer :: i, total
  real :: average
  character(len=8) :: name

  name = 'Fortran'
  total = 0
  do i = 1, 10
    total = total + i
  end do
  average = real(total) / 10.0

  print '(A,A)', 'Hello, ', trim(name)
  print '(A,I0)', 'Total: ', total
  print '(A,F6.2)', 'Average: ', average
end program first_program
```

```text
Hello, Fortran
Total: 55
Average:   5.50
```

<h3 align="center">Cómo funciona · <em>How it works</em></h3>

| | Español | English |
|:-:|---|---|
| **1** | **Elige un curso.** Lecciones cortas, en castellano o en inglés. | **Pick a course.** Short lessons in English or Spanish. |
| **2** | **Practica en un laboratorio real.** Compilas y ejecutas tu código sin instalar nada. | **Practise in a real lab.** Compile and run your code with nothing to install. |
| **3** | **Llévate un certificado.** Cualquiera puede verificarlo con su código. | **Get a certificate.** Anyone can verify it with its code. |

<p align="center">
<a href="https://stillrunning.school/es/cursos/">Cursos</a> · <a href="https://stillrunning.school/en/courses/">Courses</a> · <a href="https://stillrunning.school/es/blog/">Blog (ES)</a> · <a href="https://stillrunning.school/en/blog/">Blog (EN)</a> · <a href="https://www.youtube.com/@StillRunningSchool">YouTube</a>
</p>
