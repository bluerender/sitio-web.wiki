## Widget Carrusel en content en todo el sitio: 
_Para crear la zona del widget: en function.php del tema hijo_ [Ver enlace](https://github.com/bluerender/sitio-web/blob/main/function.php)
________
**Utilizar zona (header.php) de widget creada a proposito en function.php:** Bloque utilizado: _AR: Carrusel de entradas de 3 columnas_
`

			<?php if ( is_active_sidebar( 'carrusel' ) ) : ?>
				<div id="carrusel" class="primary-sidebar widget-area" role="complementary">
				<?php dynamic_sidebar( 'carrusel' ); ?>
				</div><!-- #primary-sidebar -->
			<?php endif; ?>

`