val equipment = player.equipment
            equipment.observe(this, Observer {
                it.name.observe(this, Observer { name ->
                    Log.d("equipment name", name)
                })

            })