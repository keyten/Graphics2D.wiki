G2D делится на Core (основные возможности и функции) и More (дополнительные функции).

* [**Core**](#g2d-core)
 * Context - контекст.
 * Shape - абстрактный класс для объектов контекста.
 * Rect - прямоугольник.
 * Circle - круг.
 * Curve - кривая (элемент пути).
 * Path - путь.
 * Image - изображение.
 * Text - текст.
 * Gradient - градиент.
 * Pattern - текстура.
* [**More**](#g2d-more)
 * Star - звезда.
 * RegularPolygon.
 * Filters.
 * BlendModes.

## [g2d (core)](Core)
### Context
* context.rect -- создание прямоугольника, принадлежащего контексту.
* context.circle -- создание круга.
* context.path -- создание пути.
* context.image -- создание изображения.
* context.text -- создание текста.
* context.gradient -- создание градиента.
* context.pattern -- создание текстуры.
* context.line -- создание пути, состоящего из 1 линии.
* context.quadratic -- создание пути, состоящего из 1 квадратичной кривой Безье.
* context.bezier -- создание пути, состоящего из 1 кубической кривой Безье.
* context.arcTo -- создание пути, состоящего из 2 кривой arcTo.
* context.on -- назначение обработчика события.
* context.once -- назначение обработчика события, срабатывающего 1 раз.
* context.off -- удаление обработчика события.
* context.fire -- вызов всех обработчиков определённого события.
* context.transform -- афинная трансформация всего контекста.
* context.translate -- смещение по (x,y) контекста.
* context.rotate -- поворот контекста.
* context.scale -- масштабирование.
* context.skew -- скос.
* context.getObjectInPoint -- возвращает объект в данной точке.
* context.push -- добавляет в обработку контекста не принадлежащие ему объекты.
* context.listener -- внутренняя функция, подключает обработку события.
* context.listenerSpecial-- внутренняя функция, подключает обработку спец. события.
* context.update -- внутренняя функция, перерисовывает контекст.

### Shape
* shape.mouse -- включает / отключает видимость объекта для мыши.
* shape.z -- возвращает / изменяет z-index объекта.
* shape.clip -- назначает объект обрезающим фигуру.
* shape.clone -- клонирует объект.
* shape.remove -- удаляет объект.
* shape.fill -- возвращает / изменяет заливку объекта.
* shape.stroke -- возвращает / изменяет обводку.
* shape.opacity -- возвращает / изменяет прозрачность.
* shape.composite -- возвращает / изменяет режим наложения.
* shape.hide -- делает объект невидимым (отключает отрисовку).
* shape.show -- делает объект видимым (включает отрисовку).
* shape.cursor -- назначает курсор при наведении мыши на объект.
* shape.shadow -- возвращает / изменяет тень объекта.
* shape.on -- назначает обработчик события.
* shape.once -- назначает обработчик события, срабатывающего 1 раз.
* shape.off -- удаляет обработчик события.
* shape.fire -- вызывает все обработчики определённого события.
* shape.isPointIn -- возвращает true, если определённая точка находится внутри объекта.
* shape.corner -- возвращает координаты определённой точки объекта.
* shape.bounds -- возвращает boundBox объекта (координаты и размеры).
* shape.transform -- применяет афинную трансформацию к объекту.
* shape.translate -- смещение по (x, y) объекта.
* shape.rotate -- поворот объекта.
* shape.scale -- масштабирование объекта.
* shape.skew -- скос объекта.
* shape.toPath -- конвертирует объект в путь.
* shape.toDataURL -- растеризует объект, возвращая изображение в data:url.
* shape.rasterize -- растеризует объект, возвращая Core.Image.
* shape.animate -- анимирует свойства объекта.
* **shape.draw** -- внутренняя функция, рисует фигуру.
* **shape.processPath** -- внутренняя функция, назначается в потомках класса для объектов, определяемых лишь своим путём.
* **shape.update** -- внутренняя функция, перерисовывает фигуру / контекст.
* **shape.prop** -- внутренняя функция, изменяет / возвращает свойство объекта.

### Rect
* rect.x
* rect.y
* rect.width
* rect.height
* rect.x1
* rect.y1
* rect.x2
* rect.y2

### Circle
* circle.cx
* circle.cy
* circle.radius

### Curve
* curve.argument
* curve.arguments
* curve.from
* curve.endsIn
* curve.process
* curve.points

### Path
* path.curve
* path.curves
* path.before
* path.after
* path.remove
* path.push
* path.add
* path.moveTo
* path.lineTo
* path.quadraticCurveTo
* path.bezierCurveTo
* path.arcTo
* path.arc
* path.closePath
* path.merge

### Image
* x, y, width, height, x1, y1, x2, y2 -- наследуются от Rect.
* image.load
* image.error
* image.crop
* image.smooth

### Text
* text.text
* text.x
* text.y
* text.lineSpace
* text.breaklines
* text.font
* text.family
* text.size
* text.bold
* text.italic
* text.align
* text.baseline
* text.underline
* text.width

### Gradient
* gradient.color
* gradient.colorMix
* gradient.colors
* gradient.reverse
* gradient.from
* gradient.to
* gradient.clone
* gradient.update
* gradient.toCanvasStyle
**Только для радиальных градиентов**
* gradient.radius
* gradient.startRadius
* gradient.center
* gradient.highlight

### Pattern
* pattern.repeat
* pattern.toCanvasStyle
* pattern.update

## [g2d (more)](More)
### Ellipse
* ellipse.cx
* ellipse.cy
* ellipse.rx
* ellipse.ry
* ellipse.kappa

### Polygon
* polygon.cx
* polygon.cy
* polygon.radius
* polygon.sides

### RoundRect
* rect.corner

### Star
* star.cx
* star.cy
* star.radius1
* star.radius2
* star.points
* star.distortion

### Video
* video.play
* video.stop

### BlendModes
* shape.composite
* Graphics2D.composites

### Filters
* shape.filter
* Graphics2D.filters

### Colors

### CatmullRom

### Bezier

### FullScreen
* context.fullscreen

### PathUtils

### CurveUtils

### CurveGradients

### TypographyLetters
* text.letterSpace
* text.letterStyle
* text.letter

### TypographyPath
* text.alongPath

### TypographyOrientation
* text.orientation

### AnimationCurves
* curve.animate
* path.animate

### AnimationGradients
* gradient.animate

### EventsMouse
### EventsKeyboard
### Sprite
### ImageAnim

### Layers
* Graphics2D.app
* app.layer
* app.width
* app.height
* app.on
* app.off
* app.fire
* app.listener
* app.listenerSpecial
* layer.rect, layer.circle, ...
* layer.z
* layer.hide
* layer.show
* layer.isVisible
* layer.opacity
* layer.toDataURL

### Groups
* ctx.group
* group.append
* group.prepend
* group.find
* group.z
* group.x
* group.y
* group.rotate
* group.scale
* group.skew
* group.transform
* group.opacity

* group.push, indexOf, sort... - все функции массивов. Если прототип Array расширен (например, подключена Prototype, Mootools или SugarJS), добавленные функции также добавятся в функции группы (но не будут перекрывать существующих).

### Particles
* ctx.particleSystem

### SVG
* ctx.importSVG
* ctx.exportSVG

### Mobile

### Layouts

### Shadows
* shape.shadows
* shape.addShadow
* shape.changeShadow
* shape.removeShadow

### Gradients
(dithering, types)

### LazyRendering
* ctx.lazy

### Projective

### Camera2D
* ctx.camera
* ctx.activateCamera - активирует изображение с камеры на весь canvas (указывается zIndex, по умолчанию 'top').
* ctx.deactivateCamera - деактивирует включённую камеру.
* camera.x
* camera.y
* camera.distance
* camera.rotation
* camera.animate