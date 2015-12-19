There is a wiki page on the original MMF site on how to set up a Clojure repl using Emacs and Cider [Getting started CSNePS/Emacs/CIDER on Linux](https://code.google.com/p/mean-mythic-ferrets/wiki/CsnepsGettingStartedLinux).

Times have moved on a bit so here is an update as of December 2015.

The OS is Ubuntu 15.04, Vivid Vervet.

Emacs 24.5 is now out but I have stayed with 24.4.

There are three major changes: the `org.clojure/tools.nrepl` is now version 0.2.12; the `cider-nrepl` is now at version 0.11.0-SNAPSHOT and Clojure 1.7 must be used.

My Leiningen `profiles.clj` file is now

     {:user
       {
         :java-cmd "java"
         :plugins [[ cider/cider-nrepl "0.11.0-SNAPSHOT"]]
         :dependencies [[org.clojure/tools.nrepl "0.2.12"]]
         :repl-options {:nrepl-middleware
                     [cider.nrepl.middleware.apropos/wrap-apropos
                      cider.nrepl.middleware.classpath/wrap-classpath`cider-nrepl`
                      cider.nrepl.middleware.complete/wrap-complete
                      cider.nrepl.middleware.debug/wrap-debug
                      cider.nrepl.middleware.format/wrap-format
                      cider.nrepl.middleware.info/wrap-info
                      cider.nrepl.middleware.inspect/wrap-inspect
                      cider.nrepl.middleware.macroexpand/wrap-macroexpand
                      cider.nrepl.middleware.ns/wrap-ns
                      cider.nrepl.middleware.pprint/wrap-pprint
                      cider.nrepl.middleware.pprint/wrap-pprint-fn
                      cider.nrepl.middleware.refresh/wrap-refresh
                      cider.nrepl.middleware.resource/wrap-resource
                      cider.nrepl.middleware.stacktrace/wrap-stacktrace
                      cider.nrepl.middleware.test/wrap-test
                      cider.nrepl.middleware.trace/wrap-trace`cider-nrepl`
                      cider.nrepl.middleware.out/wrap-out
                      cider.nrepl.middleware.undef/wrap-undef]}
          :profiles {
                  ;; activated automatically in repl task
                  :repl {:plugins [[cider/cider-nrepl "0.11.0-SNAPSHOT"]] }}
       }
     }

My CSNePS `project.clj` file is now

    (defproject Sneps3-Clojure "1.0.0-SNAPSHOT"
       :description "CSNePS - Concurrent SNePS"
       :dependencies [[org.clojure/clojure "1.7.0"]
                      [org.clojure/core.match "0.2.1"]
                      [org.clojure/core.memoize "0.5.6"]
                      [org.clojure/core.incubator "0.1.2"]
                      [org.clojure/math.numeric-tower "0.0.4"]
                      [org.clojure/math.combinatorics "0.0.7"]
                      [org.clojure/tools.trace "0.7.6"]
                      [org.clojure/tools.nrepl "0.2.3"]
                      [net.sf.jung/jung-graph-impl "2.0.1"]
                      [net.sf.jung/jung-api "2.0.1"]
                      [net.sf.jung/jung-visualization "2.0.1"]
                      [net.sf.jung/jung-io "2.0.1"]
                      [net.sf.jung/jung-algorithms "2.0.1"]
                      [net.sf.jung/jung-jai "2.0.1"]
                      [net.sf.jung/jung-3d "2.0.1"]
                      [junit/junit "3.8.2"]
                      [jdom/jdom "1.0"]
                      [org.freehep/freehep-graphicsio "2.1.4"]![emacs-cider-nrepl](http://i271.photobucket.com/albums/jj137/gallowhillfatshellhippo/emacs-cider_zpsydy7hd0s.png)
                      [org.freehep/freehep-export "2.1.3"]
                      [org.freehep/freehep-graphicsio-emf "2.1.4"]
                      [org.freehep/freehep-graphicsio-java "2.1.4"]
                      [org.freehep/freehep-graphicsio-gif "1.2.3"]
                      [org.freehep/freehep-graphicsio-pdf "2.1.4"]
                      [org.freehep/freehep-graphicsio-ps "2.1.4"]
                      [org.freehep/freehep-graphicsio-svg "2.1.4"]
                      [org.freehep/freehep-graphicsio-swf "2.1.4"]
                      [org.freehep/freehep-xml "2.1.9"]
                      [jpedal/jpedal "4.45-b-105"]
                      [org.swinglabs/swingx "1.6.1"]
                      [net.xeon/jspf.core "1.0.2"]
                      ;;[com.datomic/datomic-pro "0.9.5327"]
                      ]
       :dev [[org.clojure/![emacs-cider-nrepl](http://i271.photobucket.com/albums/jj137/gallowhillfatshellhippo/emacs-cider_zpsydy7hd0s.png)tools.namespace "0.2.4"]]
       :local-repo "local_maven_repo"
       :repositories [["FreeHEP" "http://java.freehep.org/maven2"]
                      ["jpedal" "http://maven.geomajas.org"]
                      ["local" ~(str (.toURI (java.io.File."local_maven_repo")))]]
       :source-paths ["src/clj/"]
       :source-path "src/clj/"
       :java-source-paths ["src/jvm/"] ;leiningen 2 compat.
       :java-source-path "src/jvm/" ;leiningen 1.x compat.
       :project-init (require 'clojure.pprint) 
       ;;:repl-options [:print clojure.core/println] ;[:print clojure.pprint/pprint]
       :jvm-opts ["-server"] 
       :main csneps.core.snuser)

The Emacs Cider startup should the look something like the following.

![emacs-cider-nrepl](http://i271.photobucket.com/albums/jj137/gallowhillfatshellhippo/emacs-cider_zpsydy7hd0s.png)