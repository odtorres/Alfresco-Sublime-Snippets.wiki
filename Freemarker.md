= Freemarker

Just type the command and press ctrl + space

== var
[source,xml]
----
${}
----

== result
[source,xml]
----
<#if error??>{
	"error" : "\${error?string}"
}
<#else>{
	"results" : [<#list results as result>
		{
	<#-------------- UUID -------------->
		"uuid" : "\${result.properties['sys:node-uuid']}",
	<#-------------- Name -------------->
		<#if result.properties['cm:name']??>
			"name" : "\${result.properties['cm:name']}",
	   	<#else>
	   	"name" : null,
		</#if>
	<#-------------- Created -------------->
	   	<#if result.properties['cm:created']??>
	   	"created" : "\${result.properties['cm:created']?string("dd-MM-yyyy")}"
	   	<#else>
	   	"created" : null
	   	</#if>	
		}<#if result_has_next>,</#if></#list>
	]
}
</#if>
----

== simple result
[source,xml]
----
<#if error??>{
	"error" : "\${error?string}"
}
<#else>{
	"results" : "OK"
}
</#if>
----