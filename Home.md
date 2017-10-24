\documentclass{article}
\usepackage{amsmath,amsthm,amssymb,yfonts}

\title{Complex Manifolds}
\author{Aleksander Goodier}
\date{October 2017}


\theoremstyle{plain}
\newtheorem{thm}{Theorem}[section] % reset theorem numbering for each chapter

\theoremstyle{definition}
\newtheorem{defn}[thm]{Definition} % definition numbers are dependent on theorem numbers
\newtheorem{exmp}[thm]{Example} % same for example numbers
\newtheorem{rmk}[thm]{Remark}
\newtheorem{prop}[thm]{Proposition}
\newtheorem{lemma}[thm]{Lemma}
\newtheorem*{sol}{Solution}

\begin{document}

\maketitle

\section{Introduction}

Let $V$ be a vector space over $\mathbb{R}$. 

\begin{defn}
A \textit{complex structure} on $V$ is an endomorphism (surjective homomorphism) $J:V\to V$ such that $J^2=-1$. 

A vector space $V$ endowed with a complex structure may be viewed as a complex vector space: we may define multiplication with $i$ by $iv:=J(v)$. 
\end{defn}

\begin{exmp}
There is a natural linear isomorphism $\mathbb{C}^n \iso \mathbb{R}^{2n}$:
$$(z_1,\ldots,z_n)=(x_1+iy_1,\ldots,x_n+iy_n)\arrow (x_1,y_1,\ldots,x_n,y_n)$$
The complex structure on $\mathbb{R}^{2n}$ is given by
$$J(x_1,y_1,\ldots,x_n,y_n)=(-y_1,x_1,-y_2,x_2,\ldots,-y_n,x_n),$$
since $J(x_1+iy_1,\ldots,x_n+iy_n)=(-y_1+ix_1,-y_2+ix_2,\ldots,-y_n+ix_n)$.
\end{exmp}

Let $M$ be a smooth manifold of dimension $2n$. Recall that this means $M$ has a smooth atlas of charts such that covering $M$, the transition maps between charts are smooth, and for every $x\in M$, there is an open neighbourhood $U$ containing $x$ such that $U$ is diffeomorphic to $\mathbb{R}^{2n}$.

Recall that a complex valued function is holomorphic if it is complex differentiable at every point of its domain. Complex differentiability is a strong condition: any holomorphic function is infinitely differentiable and analytic.

\begin{defn}
An atlas $\textfrak{A}$ for a smooth manifold $M\subset C^n$ is said to be \textit{holomorphic} if, for any two charts $z:U\to U'$ and $w:V\to V'$ in $\textfrak{A}$, the transition map $z\circ w^{-1}$ is holomorphic.

A holomorphic atlas uniquely determines a maximal holomorphic atlas. A maximal holomorphic atlas is called a \textit{complex structure}.

A manifold $M\subset \mathbb{C}^n$ equipped with a maximal holomorphic atlas is called a \textit{complex manifold of complex dimension} $n$.
\end{defn}

\begin{defn}
A complex manifold of complex dimension $1$ is called a \textit{Riemann surface} or a \textit{complex curve}.
\end{defn}

\begin{exmp}
$S^1$ is not a complex manifold. It has real dimension $1$, so cannot be viewed as a complex manifold. 

The Riemann Sphere, $\hat{\mathbb{C}}:=\mathbb{C}\cup\infty$, is one of the simplest examples of a Riemann surface.
\end{exmp}

Recall that a complex valued function is \textit{biholomorphic} if it is bijective and holomorphic, with holomorphic inverse. The transition maps of holomorphic charts are biholomorphic functions. They are therefore diffeomorphisms. The determinants of their derivatives, viewed as $\mathbb{R}$-linear maps, are positive (why positive - because we choose a positive basis for the tangent space? or is this the rank theorem - $\text{rank } df(p) = n (>0)$?). It follows that a holomorphic structure determines an orientation on $M$, where we choose $dx^1\wedge dy^1 \wedge \ldots \wedge dx^n \wedge dy^n$ to be the orientation of $\mathbb{C}^n$.

\begin{defn}
Let $M, N$ be complex manifolds. Then a map $f:M\to N$ is \textit{holomorphic} if, for all charts $z:U\to U'$ of $M$ and $w:V\to V'$ of $N$, the map $w\circ f \circ z^{-1}$ is holomorphic on its domain. $f$ is \textit{biholomorphic} if $f$ is bijective and both $f$ and $f^{-1}$ are holomorphic.
\end{defn}

\begin{defn}
For an open set $U\subset M$, where $M$ is a complex manifold, we define
$$\mathcal{O}(U):=\{f:U\to\mathbb{C} | f \text{ is holomorphic }\}.$$
$\mathcal{O}(U)$ is a ring under pointwise addition and multiplication of functions.
\end{defn}

\begin{rmk}
The Implicit and Inverse Function Theorems still hold in the holomorphic setting. There are corresponding notions of holomorphic immersions, holomorphic embeddings, and complex submanifolds, but not every result from the real case can be carried over to the complex case.
\end{rmk}

\begin{exmp}
If $M$ is a complex manifold and $U\subset M$ is open, then $U$ is a complex manifold with complex structure inherited from $M$. A holomorphic atlas for $U$ is $\textfrak{A}=\{\text{id}:U\to U\}$. 
\end{exmp}

\begin{exmp}[The Riemann Sphere]
Consider
$$S^2=\{(w,h)\in\mathbb{C}\times\mathbb{R}: w\bar{w}+h^2=1\}.$$
Let $N=(0,1)$ and $S=(0,-1)$ denote the North and South Poles of $S^2$ respectively. 
$$\textfrak{A}:=\{\pi_N,\bar{\pi_S}\}$$
is a holomorphic atlas, where 
$\pi_N:S^2\setminus\{N\}$ is defined by 
$$\pi_N(w,h)=\frac{w}{1-h}$$
and $\bar{\pi_S}(w,h):S^2\setminus\{S\}$ is defined by
$$\bar{\pi_S}(w,h)=\frac{\bar{w}}{1+h}.$$
The transition map is then $\bar{\pi_S}\circ\pi_N^{-1}$. 
The inverse map $\pi_N^{-1}$ is given by 
$$\pi_N^{-1}(z)=\left(\frac{2z}{1+z\bar{z}},\frac{z\bar{z}-1}{1+z\bar{z}}\right).$$
Therefore,
$$\begin{aligned}
\bar{\pi_S}\circ\pi_N^{-1}(z)&=\bar{\pi_S}\left(\frac{2z}{1+z\bar{z}},\frac{z\bar{z}-1}{1+z\bar{z}}\right)\\
&=\frac{\overline{\left(\frac{2z}{1+z\bar{z}}\right)}}{1+\frac{z\bar{z}-1}{1+z\bar{z}}}\\
&=\frac{2\bar{z}}{1+z\bar{z}+z\bar{z}-1}\\
&=\frac{1}{z}\\
\end{aligned}$$
$f(z)=1/z$ is holomorphic on $\mathbb{C}\setminus\{0\}$. Notice that if we take $\pi_S$ instead, we will get $\pi_S\circ\pi_N^{-1}(z)=1/\bar{z}$, which is not holomorphic ($1/\bar{z}$ does not satisfy the Cauchy-Riemann equations).

The Riemann Sphere is a complex manifold of complex dimension $1$ (called a Riemann surface or complex curve). The Riemann Sphere is biholomorphic to the complex line $\mathbb{C}P^1$. The complex structure on $S^2$ given by the chosen atlas (stereographic projection) is unique up to diffeomorphism.
\end{exmp}

\begin{exmp}[Complex Projective Space]
$\mathbb{C}P^n$ is the set of all complex lines in $\mathbb{C}^n$. For example, 
$\mathbb{C}P^1$ is the set of equivalence classes $(z_1,z_2)\sim(\lambda z_1, \lambda z_2)$ where $\lamdba\in\mathbb{C}$ and $|z_1|^2+|z_2|^2\neq 0$.
\end{exmp}

\end{document}
