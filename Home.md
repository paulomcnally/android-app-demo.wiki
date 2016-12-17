Welcome to the android-app-demo wiki!

# Cargar recurso basado en el nombre

http://stackoverflow.com/questions/3476430/how-to-get-a-resource-id-with-a-known-resource-name
 
    int drawableResourceId = this.getResources().getIdentifier("nameOfDrawable", "drawable", this.getPackageName());