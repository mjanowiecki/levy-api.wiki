| Name                           | machine_name                   | JSON Parent   | Type                                 | Repeatable     |
| ------------------------------ | ------------------------------ | ------------- | ------------------------------------ | -------------- |
| Advertisement                  | field_advertisement            | attributes    | Text (plain, long)                   | Not repeatable |
| Audio Notes                    | field_audio_notes              | attributes    | Text (plain, long)                   | Not repeatable |
| Composer/Artist                | field_item_author              | attributes    | Text (plain, long)                   | Not repeatable |
| Dedicatee/Title of Larger Work | field_dedicatee                | attributes    | Text (plain, long)                   | Not repeatable |
| Duplication                    | field_duplication              | attributes    | Text (plain, long)                   | Not repeatable |
| Engraver, Lithographer, Artist | field_artist                   | attributes    | Text (plain, long)                   | Not repeatable |
| First Line                     | field_first_line               | attributes    | Text (plain, long)                   | Not repeatable |
| First Line of Chorus           | field_first_line_of_chorus     | attributes    | Text (plain, long)                   | Not repeatable |
| Form of Composition            | field_form_of_composition      | attributes    | Text (plain, long)                   | Not repeatable |
| Full Title                     | field_full_title               | attributes    | Text (plain, long)                   | Not repeatable |
| Instrumentation                | field_instrumentation          | attributes    | Text (plain, long)                   | Not repeatable |
| Note                           | field_note                     | attributes    | Text (plain, long)                   | Not repeatable |
| Performer                      | field_performer                | attributes    | Text (plain, long)                   | Not repeatable |
| Publisher Location             | field_publish_location         | attributes    | Text (plain, long)                   | Not repeatable |
| Body                           | body                           | attributes    | Text (formatted, long, with summary) | Not repeatable |
| Box                            | field_box                      | attributes    | Text (plain)                         | Not repeatable |
| Item Id                        | field_item_id                  | attributes    | Text (plain)                         | Not repeatable |
| Linkup Status                  | field_linkup_status            | attributes    | Text (plain)                         | Not repeatable |
| LOC ID                         | field_loc_id                   | attributes    | Text (plain)                         | Not repeatable |
| Plate Number                   | field_plate_number             | attributes    | Text (plain)                         | Not repeatable |
| Player ID                      | field_player_id                | attributes    | Text (plain)                         | Not repeatable |
| Publication Date               | field_publish_date_text        | attributes    | Text (plain)                         | Not repeatable |
| Short Text                     | field_short_te                 | attributes    | Text (plain)                         | Not repeatable |
| Composition Metadata           | field_composition_metadata     | relationships | Entity reference                     | Repeatable     |
| Instrumentation Metadata       | field_instrumentation_metadata | relationships | Entity reference                     | Repeatable     |
| Publisher                      | field_publisher                | relationships | Entity reference                     | Not repeatable |
| Subjects                       | field_subjects                 | relationships | Entity reference                     | Repeatable     |
| Download PDF                   | field_pdf                      | relationships | File                                 | Not repeatable |
| Duplicate items                | field_duplicates               | relationships | Entity reference revisions           | Repeatable     |
| Images                         | field_images                   | relationships | Entity reference revisions           | Repeatable     |
| People                         | field_people                   | relationships | Entity reference revisions           | Repeatable     |
| Has Audio                      | field_has_audio                | attributes    | Boolean                              | Not repeatable |
| Is Public Domain               | field_force_public_domain      | attributes    | Boolean                              | Not repeatable |
| Publish Date Year              | field_publish_date_year        | attributes    | Number (integer)                     | Not repeatable |