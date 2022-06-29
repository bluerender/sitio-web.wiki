## Carrusel en content en todo el sitio: 
**Utilizar zona (header.php) de widget creada a proposito en function.php:** AR: Carrusel de entradas de 3 columnas
`

			<?php if ( is_active_sidebar( 'carrusel' ) ) : ?>
				<div id="carrusel" class="primary-sidebar widget-area" role="complementary">
				<?php dynamic_sidebar( 'carrusel' ); ?>
				</div><!-- #primary-sidebar -->
			<?php endif; ?>

`