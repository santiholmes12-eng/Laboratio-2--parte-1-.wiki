Se eligió el modelo 3 como el mejor modelo.

El modelo fue evaluado en el conjunto de test y se obtuvieron los siguientes resultados

* Accuracy (84.5%): El modelo clasifica correctamente el 84.5% de todas las radiografías.

* Precision (86.7%): De todas las predicciones positivas (neumonía), el 86.7% son realmente casos de neumonía.

* Recall (88.7%): El modelo detecta el 88.7% de todos los casos reales de neumonía.

* F1-Score (87.7%): Balance entre precision y recall, indicando un buen equilibrio en el desempeño del modelo.

**Matriz de confusión**


<img width="769" height="659" alt="matriz de confusion" src="https://github.com/user-attachments/assets/823e8b7c-9e6c-4924-ad92-ad8923e2acfd" />

* Sensibilidad: 346/(346+44) = 88.7%

* Especificidad: 181/(181+53) = 77.4%

El modelo muestra mejor desempeño detectando casos positivos (neumonía) que negativos (sin neumonía)



**Imágenes mal clasificados**




<img width="1149" height="793" alt="imagenes mal clasificadas" src="https://github.com/user-attachments/assets/3844ca63-ee4f-4d2c-ade1-c0f5bacd8577" />
