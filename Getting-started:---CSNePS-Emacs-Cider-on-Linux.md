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

The Emacs Cider startup should the look something like the following.

