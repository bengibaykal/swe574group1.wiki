DJANGO Rest Framework


* [Serializers & Nested Serializers](https://www.django-rest-framework.org/api-guide/serializers/)
A simple serializer could be created by a class implementing serializers and using it as a function as below.   

`from rest_framework import serializers`

`class CommentSerializer(serializers.Serializer):`  
    `email = serializers.EmailField()`  
    `content = serializers.CharField(max_length=200)`  
    `created = serializers.DateTimeField()`  

Translated the model instance into Python native datatypes.   
To finalise the serialization process we render the data into json.

`from rest_framework.renderers import JSONRenderer`

`json = JSONRenderer().render(serializer.data)`
`json`   
Then we may use it as:   
`serializer = CommentSerializer(comment)`
`serializer.data`

Field Level Validation Example
`from rest_framework import serializers

class BlogPostSerializer(serializers.Serializer):
    title = serializers.CharField(max_length=100)
    content = serializers.CharField()

    def validate_title(self, value):
        """
        Check that the blog post is about Django.
        """
        if 'django' not in value.lower():
            raise serializers.ValidationError("Blog post is not about Django")
        return value`    
Note: If your <field_name> is declared on your serializer with the parameter required=False then this validation step will not take place if the field is not included.

Object Level Validation   

`from rest_framework import serializers

class EventSerializer(serializers.Serializer):
    description = serializers.CharField(max_length=100)
    start = serializers.DateTimeField()
    finish = serializers.DateTimeField()

    def validate(self, data):
        """
        Check that start is before finish.
        """
        if data['start'] > data['finish']:
            raise serializers.ValidationError("finish must occur after start")
        return data`   

* [Rendering HTML & Forms](https://www.django-rest-framework.org/topics/html-and-forms/)