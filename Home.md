https://groovyconsole.appspot.com/  

//Before copying the code, click on edit mode, then copy

//Cumulative Flow

linhajira = "<cole aqui o endereço para o cumulative flow>"

patrapidview =  /(rapidView=)(\d+)/
matcher = linhajira =~ patrapidview
matcher.reset()
rapidview = matcher.collect { it[2] }
println "rapidview\t" + rapidview[0]

patswimlane = /(swimlane=)(\d+)/
matcher = linhajira =~ patswimlane
matcher.reset()
swimlanes = matcher.collect { it[2] }
println "cumulativeflow.swimlanes\t" + swimlanes.join("\t")
println "cumulativeflow.swimlanes\t" + "c(" + swimlanes.join(",") + ")"


patcolumns = /(column=)(\d+)/
matcher = linhajira =~ patcolumns
matcher.reset()
columns = matcher.collect { it[2] }
println "cumulativeflow.columns\t" + columns.join("\t")
println "cumulativeflow.columns\t" + "c(" + columns.join(",") + ")"

println "\t"


//Control Chart
linhajira = "<cole aqui o endereço para o control chart>"

patswimlane = /(swimlane=)(\d+)/
matcher = linhajira =~ patswimlane
matcher.reset()
swimlanes = matcher.collect { it[2] }
println "controlchart.swimLaneid\t" + swimlanes.join("\t")
println "controlchart.swimLaneid\t" + "c(" + swimlanes.join(",") + ")"

patquickfilter = /(quickfilter=)(\d+)/
matcher = linhajira =~ patquickfilter
matcher.reset()
quickfilter = matcher.collect { it[2] }
println "controlchart.quickfilterid\t" + quickfilter.join("\t")

patcolumns = /(column=)(\d+)/
matcher = linhajira =~ patcolumns
matcher.reset()
columns = matcher.collect { it[2] }
println "controlchart.columns\t" + columns.join("\t")
println "controlchart.columns\t" + "c(" + columns.join(",") + ")"


