age.colors = met.brewer("Isfahan1", n=18, type="continuous", direction = -1) #5-year age groups #blues = younger --> browns = older

#Counts
deaths_by_age_fig = deaths_by_age %>% 
  ggplot(aes(x = year, y = death_count, fill = age_group)) + 
geom_bar(stat = "identity", position = "stack") +
  labs(x = "Year",
       y = "Deaths") + 
  scale_fill_manual(values = age.colors, name = "Age Groups (years)") +
  guides(fill = guide_legend(nrow = 3, byrow=TRUE)) +
  facet_grid(~ ghe_level1) + 
  scale_y_continuous(labels = scales::comma) +
  theme_bw() + 
  theme(text = element_text(size = 12),
        legend.text=element_text(size=12),
        panel.grid.major = element_blank(),
        axis.text.x = element_text(angle=45,size=12,hjust = 1,vjust = 1), 
        axis.text.y = element_text(size=12),
        plot.margin=grid::unit(c(0,0,0,0), "mm"),
        plot.title = element_text(size = 20, hjust = 0.5),
        panel.background = element_blank(),
        panel.grid.minor = element_blank(), 
        axis.line = element_line(colour = "black"),
        panel.border = element_rect(colour = "black"),
        strip.background = element_blank(),
        strip.text = element_text(size = 12), #facet wrap subtitles
        legend.position = 'bottom',legend.justification='center',
        legend.background = element_rect(fill="white", size=.5, linetype="dotted"))