\begin{table}[]
\begin{tabular}{|l|l|l|}
\hline
\textbf{column name} & \textbf{data type} & \textbf{details}          \\ \hline
id                   & bigint             & not null, primary key     \\ \hline
username             & string             & not null, indexed, unique \\ \hline
email                & string             & not null, indexed, unique \\ \hline
password\_digest     & string             & not null                  \\ \hline
session\_token       & string             & not null, indexed, unique \\ \hline
created\_at          & datetime           & not null                  \\ \hline
updated\_at          & datetime           & not null                  \\ \hline
\end{tabular}
\end{table}