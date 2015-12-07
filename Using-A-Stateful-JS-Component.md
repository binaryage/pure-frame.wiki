## Using gmap 

```
(defn gmap-component []
  (let [gmap    (atom nil)
        options (clj->js {"zoom" 9})
        update  (fn [comp]
                  (let [{:keys [latitude longitude]} (reagent/props comp)
                        latlng (js/google.maps.LatLng. latitude longitude)]
                    (.setPosition (:marker @gmap) latlng)
                    (.panTo (:map @gmap) latlng)))]

    (reagent/create-class
      {:reagent-render (fn []
                         [:div
                          [:h4 "Map"]
                          [:div#map-canvas {:style {:height "400px"}}]])

       :component-did-mount (fn [comp]
                              (let [canvas  (.getElementById js/document "map-canvas")
                                    gm      (js/google.maps.Map. canvas options)
                                    marker  (js/google.maps.Marker. (clj->js {:map gm :title "Drone"}))]
                                (reset! gmap {:map gm :marker marker}))
                              (update comp))

       :component-did-update update
       :display-name "gmap-component"})))

(defn gmap-wrapper []
  (let [pos (subscribe [:current-position])]
    (fn []
      [gmap-component @pos])))
```

Notes:
  - `gmap-wrapper` does the subscription to obtain data. This an outer layer. This layer obtains data.
  - it then passes this data __as a prop__  to `gmap-component` which is the inner layer. This inner layer has the job of wrapping/managing the stateful js component. 
  - when the data (delivered by the subscription) to the outer layer changes, the inner layer, `gmap-component`, will be given a new prop - `@pos` in the case above.
  - when the inner layer is given new props, the entire set of lifecycle functions defined for it will be invoked. 
  - the render for the inner layer ALWAYS renders the same, minimal container hiccup for the component.  So it will appear to React as if nothing changes from one render to the next. The HTML is the same each time. No work to be done.
  - except that this inner layer also has other lifecycle functions. This is where the real work is done.  
  - after the render is called, `component-did-update` will be called. It has a chance to update the stateful JS component with the contents of the new props. 

## Credit

This example was developed by @jhchabran in this gist:
https://gist.github.com/jhchabran/e09883c3bc1b703a224d#file-2_google_map-cljs

