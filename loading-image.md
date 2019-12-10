// Glide: image loading library
    implementation 'com.github.bumptech.glide:glide:4.10.0'
    annotationProcessor 'com.github.bumptech.glide:compiler:4.10.0'

val enemy = Enemy("pxkYf10BTVnLDc7QWmhQ")
        enemy.name.observe(this, Observer {
            Log.d("enemy name ", it)
        })
        enemy.image.observe(this, Observer {
            Log.d("enemy image ", it)

            Glide.with(this)
                .load(it)
                .into(imageView2)


        })
        enemy.HP.observe(this, Observer {
            Log.d("enemy HP ", it.toString())
        })
        enemy.damage.observe(this, Observer {
            Log.d("enemy damage ", it.toString())
        })
        enemy.level.observe(this, Observer {
            Log.d("enemy level ", it.toString())
        })