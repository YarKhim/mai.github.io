# mai.github.io
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title>Конспект: Расстояние от точки до прямой</title>
    <!-- Подключение MathJax для отображения формул -->
    <script src="https://polyfill.io/v3/polyfill.min.js?features=es6"></script>
    <script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
    
    <style>
        body {
            font-family: "Times New Roman", Times, serif;
            font-size: 14px; /* Размер шрифта, как вы просили */
            line-height: 1.6;
            color: #000;
            max-width: 800px;
            margin: 0 auto;
            padding: 20px;
            background-color: #fff;
        }
        
        h2 {
            font-size: 18px;
            border-bottom: 1px solid #000;
            padding-bottom: 5px;
            margin-top: 30px;
        }
        
        h3 {
            font-size: 16px;
            margin-top: 20px;
        }
        
        .proof {
            border: 1px solid #ccc;
            padding: 15px;
            background-color: #f9f9f9;
            margin: 15px 0;
            border-radius: 4px;
        }
        
        .formula-block {
            text-align: center;
            margin: 15px 0;
            font-size: 15px;
        }
        
        .note {
            font-style: italic;
            color: #555;
            margin-top: 10px;
        }

        /* Стили для векторов и символов (альтернатива MathJax) */
        .vector {
            font-weight: bold;
            font-style: normal;
        }
    </style>
</head>
<body>

    <h1>Расстояние от точки до прямой. Нормальное уравнение прямой</h1>

    <h2>1. Нормальное уравнение прямой</h2>
    <p>Рассмотрим прямую \(l\): \((0,0) \notin l\).</p>
    <p>Построим перпендикуляр \(OP \perp l\), где \(|OP| = p\).</p>
    <p>Для произвольной точки \(M(x,y) \in l\) вектор \(\vec{OM} = \{x; y\}\).</p>
    <p>Рассмотрим проекцию вектора \(\vec{OM}\) на направление \(OP\):</p>
    <div class="formula-block">
        \(Пр_{OP} \vec{OM} = \vec{OM} \cdot \vec{e}_{OP}\)
    </div>
    <p>Где единичный вектор \(\vec{e}_{OP} = \{ \cos\alpha; \sin\alpha \}\).</p>
    
    <p>В результате получаем <strong>нормальное уравнение прямой (10)</strong>:</p>
    <div class="formula-block" style="border: 1px solid #000; padding: 5px;">
        \[
 x \cos\alpha + y \sin\alpha - p = 0 
\]
    </div>

    <h2>2. Отклонение точки от прямой</h2>
    <p><strong>Определение:</strong> Отклонение \(\delta\) от точки \(A\) от прямой \(l\) — это \(+ \delta\), если \(A\) и \((0,0)\) лежат по разные стороны \(l\), и \(-\delta\), если \(A\) и \((0,0)\) по одну сторону \(l\).</p>

    <h3>Теорема</h3>
    <p>Отклонение точки \(A(x_0, y_0)\) от прямой \(l\), заданной уравнением (10), определяется по формуле:</p>
    <div class="formula-block">
        \[
 \delta = x_0 \cos\alpha + y_0 \sin\alpha - p \quad (11) 
\]
    </div>

    <div class="proof">
        <h3>Доказательство</h3>
        <p>Рассмотрим проекцию вектора \(\vec{OA}\) на направление нормали \(OP\):</p>
        <div class="formula-block">
            \[
 Пр_{OP} \vec{OA} = x_0 \cos\alpha + y_0 \sin\alpha = \begin{cases} p + d, & \text{по разные стороны} \\ p - d, & \text{по одну сторону} \end{cases} 
\]
        </div>
        <p>Отсюда следует:</p>
        <div class="formula-block">
            \[
 x_0 \cos\alpha + y_0 \sin\alpha = \pm d = \delta 
\]
        </div>
        <p><strong>Следствие:</strong> Расстояние от точки до прямой \(d\) равно модулю отклонения:</p>
        <div class="formula-block">
            \[
 d = |\delta| = |x_0 \cos\alpha + y_0 \sin\alpha - p| 
\]
        </div>
    </div>

    <h2>3. Переход от общего уравнения к нормальному (Лемма)</h2>
    <p>Пусть задано общее уравнение прямой \(l: Ax + By + C = 0\).</p>
    <p>Вводится нормирующий множитель:</p>
    <div class="formula-block">
        \[
 \mu = \pm \frac{1}{\sqrt{A^2 + B^2}} \quad (\mu \in <0) 
\]
    </div>
    <p>Умножаем обе части уравнения на \(\mu\):</p>
    <div class="formula-block">
        \[
 \frac{A}{\sqrt{A^2+B^2}} x + \frac{B}{\sqrt{A^2+B^2}} y + \frac{C}{\sqrt{A^2+B^2}} = 0 
\]
    </div>
    <p>Где коэффициенты: \(\frac{A}{\sqrt{A^2+B^2}} = \cos\alpha\), \(\frac{B}{\sqrt{A^2+B^2}} = \sin\alpha\), \(\frac{C}{\sqrt{A^2+B^2}} = -p\).</p>
    
    <p>Подставляем в формулу расстояния:</p>
    <div class="formula-block">
        \[
 d = |x_0 \cos\alpha + y_0 \sin\alpha - p| = \left| x_0 \cdot \frac{A}{\sqrt{A^2+B^2}} + y_0 \cdot \frac{B}{\sqrt{A^2+B^2}} + \frac{C}{\sqrt{A^2+B^2}} \right| 
\]
    </div>
    
    <p>Итоговая формула расстояния от точки до прямой:</p>
    <div class="formula-block" style="border: 1px solid #000; padding: 5px;">
        \[
 d = \frac{|Ax_0 + By_0 + C|}{\sqrt{A^2 + B^2}} 
\]
    </div>

    <h2>4. Пример (из конспекта)</h2>
    <p>Точка \(A\) — вершина квадрата. \(A(1; 2)\).</p>
    <p>Прямая \(l: 2x + 3y + 8 = 0\) — сторона квадрата.</p>
    <p>Найти площадь квадрата \(S_{кв}\).</p>
    
    <p>Площадь квадрата равна \(S_{кв} = d^2\), где \(d\) — расстояние от вершины до противоположной стороны.</p>
    <div class="formula-block">
        \[
 d = \frac{|2 \cdot 1 + 3 \cdot 2 + 8|}{\sqrt{2^2 + 3^2}} = \frac{|2 + 6 + 8|}{\sqrt{4 + 9}} = \frac{16}{\sqrt{13}} 
\]
    </div>
    <p>Тогда площадь:</p>
    <div class="formula-block">
        \[
 S_{кв} = d^2 = \left( \frac{16}{\sqrt{13}} \right)^2 = \frac{256}{13} 
\]
    </div>

</body>
</html>
