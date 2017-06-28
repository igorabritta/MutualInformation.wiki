\subsection{Informação Mútua}\label{sec:infmutua}

Informação mútua é a medida do conjunto de informações que uma variável têm sobre outra variável.

A escolha desse método deve-se a característica estatística das variáveis descritas na seção~\ref{sec:var_dis}, como será visto na seção~\ref{cap:resultados}, essas variáveis não são Gaussianas, portanto, existem dependências de ordens superiores que não podem ser percebidas utilizando a análise de correlação.

\subsubsection{Entropia}\label{sec:entropia}

Primeiro iremos introduzir o conceito de entropia, que é a medida da incerteza de uma variável randômica. Dado uma variável discreta randômica X, com M símbolos diferentes e estatisticamente independentes, e se quando o símbolo de ordem j for transmitido a informação transportada for ${I_j} =  - {\log _b}{P_j}$, nossa entropia associada aos M símbolos da fonte X será a média ponderada das auto-informações de cada símbolo.

Definição: A entropia $H\left( X \right)$ de uma variável randômica discreta é definida como \cite{cover2012elements}:

\begin{equation}\label{eq:49}
   H\left( X \right) = \sum\limits_{j = 1}^M {{P_j}} {I_j} =  - \sum\limits_{j = 1}^M {{P_j}} {\log _b}{P_j}
\end{equation}

Onde ${P_j}$ é a probabilidade do símbolo \emph{j}.

Propriedade 1 : $H\left( X \right) \ge 0$

	Prova: $0 \le {P_j} \le 1$ implica em $ - {\log _b}{P_j} \ge 0$

Propriedade 2 : ${H_b}\left( X \right) = {\log _b}a{H_a}\left( X \right)$

	Prova: ${\log _b}p = {\log _b}a{\log _a}p$

A segunda propriedade da entropia nos demonstra que é possível a mudança de base do logaritmo da definição, \emph{b} = 2 (bit), \emph{b} = \emph{e} (nat) e \emph{b} = 10 (hartley).

\subsubsection{Entropia Condicional}\label{sec:entropiacond}

Na maioria dos problemas existem diversas variáveis e em muitas vezes existe informação comum entre elas, portanto, é importante definirmos o conceito de entropia condicional.
	
Vamos admitir que existem duas variáveis aleatórias X e Y, com M e N possibilidades respectivamente, então $P\left( {{x_i},{y_j}} \right)$ é a nossa probabilidade conjunta de ocorrência e $P\left( {{y_j}|{x_i}} \right)$ é a probabilidade condicional de ${y_j}$ ocorrer dado  ${x_i}$ ter ocorrido.

A entropia condicional de Y  dado a ocorrência de ${x_i}$ é definida como:

\begin{equation}\label{eq:09}
    H\left( {Y|{x_i}} \right) = \mathop \sum \limits_{j = 1}^{N} P\left( {{y_j}|{x_i}} \right){\log _b}\frac{1}{{P\left( {{y_j}|{x_i}} \right)}} =  - \mathop \sum \limits_{j = 1}^{N} P\left( {{y_j}|{x_i}} \right){\log _b}P\left( {{y_j}|{x_i}} \right)
\end{equation}

A entropia condicional de Y dado X é definida como a média ponderada de $H\left( {Y|{x_i}} \right)$ para todos os valores de ${x_i}$:

\begin{equation}\label{eq:10}
    H\left( {Y|X} \right) = \mathop \sum \limits_{i = 1}^{M} P\left( {{x_i}} \right)H\left( {Y|{x_i}} \right) =  - \mathop \sum \limits_{i = 1}^{M} \mathop \sum \limits_{j = 1}^{N} P\left( {{x_i}} \right)P\left( {{y_j}|{x_i}} \right){\log _b}P\left( {{y_j}|{x_i}} \right)
\end{equation}

A entropia conjunta é definida como:

\begin{equation}\label{eq:11}
    H\left( {X,Y} \right) = \mathop \sum \limits_{i = 1}^{M} \mathop \sum \limits_{j = 1}^{N} P\left( {{x_i},{y_j}} \right){\log _b}\frac{1}{{P\left( {{x_i},{y_j}} \right)}}
\end{equation}

%Após a definição dos conceitos anteriores é possível entender o que é a Informação Mútua Média.
%	
%A entropia $H\left( X \right)$ representa a incerteza \emph{"a priori"} sobre a entrada do canal antes de observarmos a saída.
%	
%A entropia condicional $H\left( {X|Y} \right)$ representa  a incerteza \emph{"a posteriori"} sobre a entrada do canal depois de observarmos sua saída. É a incerteza que resta sobre o acontecimento X após conhecermos o acontecimento Y.
%
%A diferença entre $H\left( X \right) - H\left( {X|Y} \right)$ é a incerteza sobre a entrada que é eliminada ao observarmos a saída, ou seja, é a redução da incerteza sobre X que  ganhamos ao observarmos Y. Por exemplo, se continuarmos exatamente com as mesmas dúvidas sobre X ao observarmos Y, então nenhuma incerteza foi reduzida: $H\left( X \right) - H\left( {X|Y} \right) = 0$.

A diferença entre $H\left( X \right) - H\left( {X|Y} \right)$ chama-se Informação mútua média entre a as variáveis X e Y , e representa a incerteza de uma variável em relação a outra, ou seja, é a redução da incerteza sobre X que  ganhamos ao observarmos Y.
	
Definição: A Informação Mútua entre as variáveis X e Y é dada por:

\begin{equation}\label{eq:13}
    \begin{array}{l}
 I\left( {X;Y} \right) = H\left( X \right) - H\left( {X|Y} \right) \\
  = \sum\limits_{i = 1}^M P \left( {{x_i}} \right){\log _b}\frac{1}{{P\left( {{x_i}} \right)}} - \sum\limits_{i = 1}^M {} \sum\limits_{j = 1}^N P \left( {{y_j}} \right)P\left( {{x_i}|{y_j}} \right){\log _b}\frac{1}{{P\left( {{x_i}|{y_j}} \right)}} \\
 \end{array}
\end{equation}

Mas, $P\left( {{x_i}} \right) = \mathop \sum \limits_{j = 1}^{N} P\left( {{x_i},{y_j}} \right)$ e $P({x_i},{y_j}) = P({x_i})P({y_j}|{x_i})$(regra de Bayes), logo:

\begin{equation}\label{eq:14}
    \begin{array}{l}
 I\left( {X;Y} \right) = \sum\limits_{i = 1}^M {} \sum\limits_{j = 1}^N P \left( {{x_i},{y_j}} \right)\left[ {{{\log }_b}\frac{1}{{P\left( {{x_i}} \right)}} + {{\log }_b}\frac{{P\left( {{x_i},{y_j}} \right)}}{{P\left( {{y_j}} \right)}}} \right] \\
  = \sum\limits_{i = 1}^M {} \sum\limits_{j = 1}^N P \left( {{x_i},{y_j}} \right){\log _b}\frac{{P\left( {{x_i},{y_j}} \right)}}{{P\left( {{x_i}} \right)P\left( {{y_j}} \right)}} = \sum\limits_{i = 1}^M {} \sum\limits_{j = 1}^N P \left( {{x_i},{y_j}} \right)I({x_i},{y_j}) \\
 \end{array}
\end{equation}

Onde, $I\left( {{x_i},{y_j}} \right)$ é a informação mútua e é definida como:

\begin{equation}\label{eq:15}
    I\left( {{x_i},{y_j}} \right) = {\log _b}\frac{{P\left( {{x_i},{y_j}} \right)}}{{P\left( {{x_i}} \right)P\left( {{y_j}} \right)}} = {\log _b}\frac{{P\left( {{y_j}|{x_i}} \right)}}{{P\left( {{y_j}} \right)}} = {\log _b}\frac{{P\left( {{x_i}|{y_j}} \right)}}{{P\left( {{x_i}} \right)}}
\end{equation}

Podemos estabelecermos as relações entre as diferentes entropias e a informação mútua média se usarmos o diagrama de Venn(Figura~\ref{fig:5T16}).

\begin{figure}[H]
	\centering
	\includegraphics[width=7cm]{./textuais/desenvolvimento/figuras/venn.pdf}\\
	\caption{Diagrama de Venn da relação entre as entropias condicionais, entropia conjunta e informação média mútua}
	\label{fig:5T16}
\end{figure}

Deste diagrama podemos extrair as propriedades:

\begin{itemize}
  \item $H\left( {X,Y} \right) = H\left( X \right) + H\left( {Y{\rm{|}}X} \right) = H\left( Y \right) + H(X|Y)$;
  \item $H\left( {X,Y} \right) \le H\left( X \right) + H(Y)$;
  \item $H\left( {X|Y} \right) \le H(X)$;
  \item $H\left( {Y|X} \right) \le H(Y)$;
  \item $I\left( {X;Y} \right) = H\left( X \right) - H\left( {X|Y} \right) = H\left( Y \right) - H(Y|X)$;
  \item $I\left( {X;Y} \right) = H\left( X \right) + H\left( Y \right) - H\left( {X,Y} \right)$.
\end{itemize}

Seja XY um conjunto discreto de pares $\left( {{x_i},{y_j}} \right)$ . A informação mútua média entre eles satisfaz $I\left( {X;Y} \right) \ge 0$ , onde a igualdade só é satisfeita se e somente se X e Y forem estatisticamente independentes.

Demonstração de $I\left( {X;Y} \right) = 0$ :

\begin{equation}\label{eq:16}
    I\left( {X;Y} \right) = \mathop \sum \limits_{i = 1}^{M} \mathop \sum \limits_{j = 1}^{N} P\left( {{x_i},{y_j}} \right)I({x_i},{y_j})
\end{equation}

Onde,

\begin{equation}\label{eq:17}
    I\left( {{x_i},{y_j}} \right) = {\log _b}\frac{{P\left( {{x_i},{y_j}} \right)}}{{P\left( {{x_i}} \right)P\left( {{y_j}} \right)}} = {\log _b}\frac{{P\left( {{y_j}|{x_i}} \right)}}{{P\left( {{y_j}} \right)}} = {\log _b}\frac{{P\left( {{x_i}|{y_j}} \right)}}{{P\left( {{x_i}} \right)}}
\end{equation}

Então,

\begin{equation}\label{eq:18}
    I\left( {X;Y} \right) = \mathop \sum \limits_{i = 1}^{M} \mathop \sum \limits_{j = 1}^{N} P\left( {{x_i},{y_j}} \right){\log _b}\frac{{P\left( {{x_i}|{y_j}} \right)}}{{P\left( {{x_i}} \right)}} = \mathop \sum \limits_{i = 1}^{M} \mathop \sum \limits_{j = 1}^{N} P\left( {{x_i},{y_j}} \right){\log _b}\frac{{P\left( {{y_j}|{x_i}} \right)}}{{P\left( {{y_j}} \right)}}
\end{equation}

Como,

\begin{equation}\label{eq:19}
    \mathop \sum \limits_{i = 1}^{M} \mathop \sum \limits_{j = 1}^{N} P\left( {{x_i},{y_j}} \right) = 1
\end{equation}

Para, $I\left( {X;Y} \right) = 0$ $\rightarrow$ $P\left( x \right) = P\left( {x|y} \right)$ e $P\left( y \right) = P\left( {y|x} \right)$, ocorrendo somente quando x e y são estatisticamente independentes.