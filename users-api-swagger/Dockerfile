# imagem oficial do Swagger UI
FROM swaggerapi/swagger-ui:latest

# copia o swagger.yaml para dentro do container
COPY src/swagger.yaml /usr/share/nginx/html/swagger.yaml

# porta padrão do container
ENV PORT=80

# cria um initializer responsável por configurar o Swagger UI ao carregar a página
RUN echo "window.onload = function() {  \
    const ui = SwaggerUIBundle({  \
    url: '/swagger.yaml',  \
    dom_id: '#swagger-ui',  \
    presets: [SwaggerUIBundle.presets.apis, SwaggerUIStandalonePreset],  \
    layout: 'StandaloneLayout'  \
    });  \
    window.ui = ui; };" \
    > /usr/share/nginx/html/swagger-initializer.js

# expõe a porta 80
EXPOSE 80
